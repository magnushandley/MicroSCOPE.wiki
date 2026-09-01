# Systematic uncertainties in `HistFitModule`

`HistFitModule` builds a binned, simultaneous likelihood with ROOT
HistFactory. The central idea is to keep the event-level construction of an
uncertainty separate from its representation in the fit:

1. Nominal and varied event samples are converted to BDT-score histograms
2. Multisim and detector variations are summarised as absolute bin-to-bin
   covariance matrices
3. Each covariance is diagonalised into independent eigenmodes
4. Every retained eigenmode is supplied to HistFactory as a correlated
   `HistoSys` nuisance parameter

This preserves correlations between bins without requiring one fit parameter
for every original universe or detector variation. Normalisation and shape
changes are retained unless a particular uncertainty is explicitly defined as
normalisation-only.

The same systematic model is built in blinded and unblinded operation.
Blinding changes the plots and whether the observed limit is reported; it does
not disable nuisance parameters.

## Uncertainty model at a glance

| Uncertainty | Affected sample | HistFactory representation | Correlation scope |
| --- | --- | --- | --- |
| Observed counts | Data | Binned Poisson likelihood | Per channel and bin |
| Nominal-template statistics | Signal, overlay, dirt, beam-off | `ActivateStatError`, Poisson constraint, 1% threshold | Bin-local |
| Interaction model | Overlay | Covariance eigenmode `HistoSys` | Across bins within one physical channel |
| Flux | Overlay | Covariance eigenmode `HistoSys` | Across bins within one physical channel |
| Hadron reinteraction | Overlay | Covariance eigenmode `HistoSys` | Across bins within one physical channel |
| Background detector variations | Overlay | Added to the overlay covariance before diagonalisation | Across bins within one physical channel |
| Signal detector variations | Signal | Independently diagonalised `HistoSys` | Across bins within one physical channel |
| Signal normalisation | Signal | `OverallSys` | Channels sharing the built-in nuisance name |
| Dirt normalisation | Dirt | `HistoSys` with 0x/2x templates | Global: all dirt samples, channels, and CR/SR slices |

The overlay multisim and background detector matrices are summed before they
are diagonalised. Consequently, the fitted overlay eigenmodes can be mixtures
of interaction, flux, reinteraction, and detector effects. Signal detector
uncertainty is diagonalised separately and is attached only to signal.

## Samples and configuration structure

The following lists are aligned by position and must describe the same number
of inputs:

```text
HistFitModule.InputFiles     ...
HistFitModule.SampleLabels   ...
HistFitModule.SampleChannels ...
HistFitModule.SampleTypes    ...
HistFitModule.SampleWeights  ...
HistFitModule.TestFractions  ...  # optional
```

`SampleChannels` groups samples into physical HistFactory channels. Each
channel must contain exactly one `data` sample, at least one `signal` sample,
and at least one background sample. The supported sample types are:

| `SampleTypes` value | Purpose | Included as a nominal fit sample? | Event weight used for the BDT histogram |
| --- | --- | --- | --- |
| `beamoff` | Beam-off background | Yes | Unweighted |
| `overlay` | Nominal simulated background | Yes | `weight_cv` |
| `dirt` | Dirt background | Yes | `weight_cv` |
| `signal` | Nominal signal | Yes | Unweighted |
| `data` | Observed data | Used as channel data | Unweighted |
| `detvarcv` | Detector-variation CV reference | No; covariance input only | `weight_cv` |
| `detvar` | Background detector variation | No; covariance input only | `weight_cv` |
| `signaldv` | Signal detector variation | No; covariance input only | Unweighted |

The effective global normalisation of sample `s` is

```text
g_s = SampleWeights_s / abs(TestFractions_s)
```

where an omitted `TestFractions` list is equivalent to a fraction of one.
Covariance construction also includes `RateScaling`:

```text
g_s,covariance = g_s * RateScaling.
```

`RateScaling` is applied to nominal bin contents before the fit. Nominal
histogram errors are scaled by `sqrt(RateScaling)`, preserving the statistical
interpretation of a rate-rescaled sample.

## Statistical uncertainties

### Data statistics

The data histogram is passed to `Channel::SetData`, so each observed bin enters
the ordinary HistFactory binned Poisson likelihood. ROOT error bars stored on
the data histogram are not converted into extra nuisance parameters.

### Template statistics

Every nominal signal, overlay, dirt, and beam-off sample calls
`ActivateStatError()`. Channels use:

```cpp
chan.SetStatErrorConfig(0.01, "Poisson");
```

The stored `Sumw2` errors therefore produce Poisson-constrained, bin-local
template-statistics nuisances when the relevant combined relative uncertainty
exceeds 1%. These nuisances are separate from the coherent bin-to-bin shifts
derived from systematic covariance matrices.

## Overlay multisim covariance

Three multisim sources are built for each nominal `overlay` sample. Their
branch mapping is currently fixed in `HistFitModule::Initialise`:

| Source | Universe branch | Source CV branch | Global/fallback CV branch |
| --- | --- | --- | --- |
| Interaction model | `weightsGenie` | `weight_cv_untuned` | `weight_cv` |
| Flux | `weightsPPFX` | `weight_cv_noppfx` | `weight_cv` |
| Hadron reinteraction | `weightsReint` | `weight_cv` | `weight_cv` |

For a valid encoded universe weight, an event contributes

```text
(universe weight / 1000) * source CV weight * global scale.
```

An encoded weight is accepted when it is greater than zero, less than 60000,
and not exactly 1000. Other values fall back to the global CV weight times the
global scale.

For source `s`, the covariance is evaluated relative to the fixed nominal
overlay prediction:

```text
C_s(i,j) = (1 / N) * sum_u [(n_u(i) - n_CV(i))
                          * (n_u(j) - n_CV(j))].
```

The reference is the nominal histogram, rather than the mean universe, and
the normalisation is `1/N`, not `1/(N-1)`. Underflow and overflow are omitted.
Both rate and shape changes are retained, and finite MC noise is not
subtracted. The three sources are treated as independent and added:

```text
C_multisim = C_interaction + C_flux + C_reinteraction.
```

## Background detector variations

A channel can provide one `detvarcv` sample and one or more `detvar` samples.
If any `detvar` inputs are supplied, the CV input is required; a channel with
real detector inputs must also have exactly one nominal overlay sample.

For each variation:

1. variation events are matched to the detector CV sample by
   `(run, sub, evt)`;
2. the matched sample is histogrammed using `weight_cv`;
3. its global normalisation is multiplied by
   `N_before_matching / N_after_matching`; and
4. the result is compared with the scaled detector CV histogram.

The one-sided variations form

```text
C_det(i,j) = sum_v [(n_v(i) - n_detCV(i))
                  * (n_v(j) - n_detCV(j))].
```

There is no division by the number of detector variations. The quadrature sum
of all variation shifts is capped at 75% of the absolute detector-CV
prediction in each bin. A diagonal rescaling is applied as `D C D`, so the
associated off-diagonal correlations are rescaled consistently.

The result is assigned to the nominal overlay sample:

```text
C_overlay = C_multisim + C_det.
```

It is not attached to dirt or beam-off. Differences caused by the finite
statistics of the CV and variation samples are not explicitly subtracted.

## Signal detector variations

Signal detector systematics use the nominal `signal` sample as their CV and
one or more `signaldv` inputs as variations. There is no separate signal
detector-CV sample. If `signaldv` inputs are present, the channel must have
exactly one nominal signal sample.

The matching, normalisation restoration, one-sided outer-product covariance,
and 75% per-bin cap are the same as for background detector variations, except
that signal histograms are unweighted per event:

```text
C_signal_det(i,j) = sum_v [(n_v(i) - n_signal(i))
                         * (n_v(j) - n_signal(j))].
```

A detector variation with no events before matching, or no events remaining
after matching, causes an error rather than silently contributing an empty
template. This covariance is diagonalised independently of the overlay
covariance and is attached only to the nominal signal sample.

Because the covariance is a sum of one-sided outer products, its diagonal is
the quadrature sum of all variation shifts before capping. It can therefore
be larger than any individual variation-to-CV ratio.

## Normalisation-only uncertainties

### Signal normalisation

Every signal sample receives the common parameter of interest
`SigXsecOverSim` and a channel-dependent `OverallSys`. In multi-channel mode,
the current signal-normalisation mapping is built into
`SignalNormSystematicForChannel` rather than read from configuration:

| Channel family | Nuisance | Low/high response |
| --- | --- | --- |
| KDAR channels supported by the implementation | `signal_KDAR_norm_30pct` | 0.7 / 1.3 |
| Upstream channels supported by the implementation | `signal_upstream_norm_40pct` | 0.6 / 1.4 |

The exact supported channel names are currently `run4b_KDAR`, `run5_KDAR`,
`run4b_upstream`, and `run5_upstream`, with optional `_cr` and `_sr` suffixes.
Other names fail validation when the model is built. Legacy single-channel
mode uses `signal_norm_30pct` with a 0.7/1.3 response.

Nuisances are correlated by name. Thus channels in the same family share a
normalisation nuisance, while the two families are independent. Signal
detector eigenmodes remain statistically independent of this normalisation
nuisance, even though detector covariances retain rate changes.

### Dirt normalisation

All nominal dirt samples receive one shared nuisance named
`dirt_norm_100pct`. Its templates are

```text
low(i)  = 0 * dirt(i)
high(i) = 2 * dirt(i).
```

This is a symmetric 100% normalisation uncertainty at plus or minus one
standard deviation. `HistoSys` is used because the lower template is exactly
zero. Reusing the same nuisance name fully correlates every dirt bin, every
physical channel, and both CR/SR slices when region splitting is enabled.

## From covariance to HistFactory nuisances

For an absolute covariance matrix `C`, the module performs

```text
C = V diag(lambda) V^T.
```

For every finite, nonzero eigenmode `k`, it writes templates around the fully
scaled nominal sample:

```text
delta_k(i) = V(i,k) * sqrt(lambda_k)
low_k(i)   = max(0, nominal(i) - delta_k(i))
high_k(i)  = max(0, nominal(i) + delta_k(i)).
```

Each pair is attached with `AddHistoSys`. Materially negative eigenvalues are
rejected; tiny negative numerical artifacts are set to zero, and zero-shift
modes are skipped. The nonnegative-bin clamp prevents invalid templates, but
means the final morphing does not exactly reproduce the input covariance if a
downward eigenvariation would otherwise make a bin negative.

Default nuisance names include the physical channel, so overlay and signal
detector eigenmodes are independent between physical channels. Despite names
such as `overlay_shape_*`, these modes contain both normalisation and shape
effects.

## Blinded and unblinded operation

Blinding is selected with:

```text
HistFitModule.BlindData True   # blinded presentation
HistFitModule.BlindData False  # unblinded presentation
```

Both modes construct the same nominal templates, covariance matrices,
nuisances, workspace, and expected-limit calculation.

With `BlindData=True`, data points are omitted from the prefit plots and the
observed limit and observed-limit scan are not printed or plotted. With
`BlindData=False`, the module writes stacked data/MC plots with a ratio panel
and reports the observed limit. The unblinded prefit band contains:

- the diagonal of the combined overlay covariance;
- the shared 100% dirt-normalisation covariance; and
- the nominal beam-off, overlay, and dirt template-statistical variances.

Signal uncertainties are not part of this prefit band because signal is drawn
separately from the background denominator.

> **Important:** `BlindData=True` does not remove or replace real data. Unless
> `UseAsimovData=True`, the real data histogram is still stored as `obsData`
> and passed to the asymptotic calculator. The switch only suppresses its
> presentation and the observed result.

`PlotSignalScale` is a display-only multiplier for the signal curve. It must be
in `(0,1]` and does not alter saved fit templates, covariance construction, the
workspace, or limits.

## Configuration quick reference

| Key | Default | Effect |
| --- | --- | --- |
| `HistFitModule.BlindData` | `False` | Hides data in prefit plots and suppresses the observed result when true |
| `HistFitModule.RateScaling` | `1.0` | Globally rescales nominal rates and all covariance inputs |
| `HistFitModule.PlotSignalScale` | `1.0` | Display-only signal multiplier in `(0,1]` |
| `HistFitModule.PlotSystematicsDebug` | `False` | Writes additional covariance diagnostics |
| `HistFitModule.SplitBDTRegions` | `False` | Splits each physical channel into correlated `_cr` and `_sr` channels |
| `HistFitModule.SignalRegionTopBins` | `5` | Number of highest visible BDT bins assigned to the SR |
| `HistFitModule.UseAsimovData` | `False` | Replaces observed data with deterministic background-based data |
| `HistFitModule.AsimovOverlayOffsetFraction` | `0.0` | Extra fraction of overlay added to selected Asimov regions |
| `HistFitModule.AsimovOverlayOffsetRegions` | `control` | Selects `control`, `signal`, or `all` for the Asimov offset |
| `HistFitModule.WriteSRConstraintComparison` | `False` | Runs and writes the optional SR constraint diagnostic |
| `HistFitModule.SRConstraintComparisonFitMode` | `cr_only` | Selects `cr_only` or `simultaneous` for that diagnostic |
| `HistFitModule.DetVarCovarianceTransfers` | Not set | Defines optional `target:source` detector-covariance transfers |
| `HistFitModule.DetVarCovarianceTransferMode` | `fractional` | Selects the transfer algorithm; only `fractional` is supported |

## Optional functionality

The following features are implemented but need not be enabled in a standard
blinded or unblinded configuration.

### Detector-covariance transfer

A detector covariance can be borrowed from a source channel when a target
channel has no real detector-variation inputs:

```text
HistFitModule.DetVarCovarianceTransfers target_channel:source_channel
HistFitModule.DetVarCovarianceTransferMode fractional
```

Multiple `target:source` mappings may be supplied. `fractional` is currently
the only supported mode. The source absolute covariance is converted to a
fractional covariance using the source detector CV, then converted back to an
absolute covariance with the target's fully scaled nominal overlay:

```text
F_source(i,j) = C_source(i,j) / [n_source(i) n_source(j)]
C_target(i,j) = F_source(i,j) * n_target(i) n_target(j).
```

Practical constraints are:

- source and target must be different configured channels;
- the source must contain real `detvarcv`/`detvar` inputs;
- the source must be processed before the target so its covariance is cached;
- real detector inputs on the target take precedence and disable the transfer;
- if bin counts differ, only the common leading range is copied and unmatched
  target bins receive zero transferred covariance; and
- differing dynamic bin edges produce a warning because the transfer is only
  an approximation.

Transfers apply only to the background detector covariance. They do not
transfer signal detector uncertainty.

### Control-region/signal-region splitting

```text
HistFitModule.SplitBDTRegions True
HistFitModule.SignalRegionTopBins 5
```

Each physical channel is split into `_cr` and `_sr` HistFactory channels. The
highest `SignalRegionTopBins` visible BDT bins form the SR; at least one bin
must remain in the CR.

The full covariance is constructed before slicing. Corresponding CR and SR
eigenvariations reuse the same nuisance names, preserving the original
correlation between regions. Signal normalisation and dirt normalisation are
also shared across the slices. With the default `SplitBDTRegions=False`, all
BDT bins instead enter one channel and low-score bins constrain high-score
predictions through ordinary simultaneous profiling.

### Asimov data and injected overlay offsets

```text
HistFitModule.UseAsimovData True
HistFitModule.AsimovOverlayOffsetFraction 0.0
HistFitModule.AsimovOverlayOffsetRegions all
```

When enabled, each data histogram is deterministically replaced by

```text
N_Asimov = beamoff + overlay + dirt + offset_fraction * overlay.
```

Signal is not included and no random fluctuation is generated. The region
selector can be `control`, `signal`, or `all`; it controls only where the extra
overlay term is applied. Background-only replacement occurs in every channel.
Region-specific settings require `SplitBDTRegions=True`, so an unsplit Asimov
configuration must select `all`.

Asimov replacement is independent of `BlindData`: `UseAsimovData` controls the
data entering the workspace, while `BlindData` controls presentation of the
result.

### SR constraint comparison

```text
HistFitModule.WriteSRConstraintComparison True
HistFitModule.SRConstraintComparisonFitMode cr_only
```

This diagnostic requires `SplitBDTRegions=True`. It writes pre-fit and
post-fit SR predictions and can constrain nuisances using either a CR-only fit
(`cr_only`) or the simultaneous model (`simultaneous`). The feature is a
diagnostic and does not change the main model definition.

### Diagnostic covariance plots

```text
HistFitModule.PlotSystematicsDebug True
```

This writes absolute covariance, fractional covariance, and correlation plots
for the constructed overlay and signal matrices. Detector-variation
CV/variation comparison and ratio plots are currently produced whenever a
detector covariance is built, independently of this switch. Plotting does not
add or modify fit nuisances.

### Legacy single-channel mode

If `SampleChannels` is omitted, all inputs are assigned to one legacy channel.
Legacy nuisance and histogram names are used, including the built-in 30%
signal normalisation. New configurations should normally provide explicit
channel labels.

## Implemented pieces that are not active fit uncertainties

- The measurement is configured with a 1% luminosity error, but `Lumi` is also
  declared constant. It is fixed and is **not** a profiled POT/luminosity
  uncertainty.
- The source contains a private helper and commented examples for a 30%
  overlay `ShapeSys` and a 30% overlay `OverallSys`. Neither is attached to the
  current model and neither has a public configuration switch.
- `SystematicsUtil` also exposes generic covariance combination,
  eigen-decomposition, nuisance-vector, and plotting helpers. They are useful
  to developers, but only the paths described above are wired into
  `HistFitModule`'s fit construction.

## Current limitations

The following are not part of the current fit model:

- signal multisim uncertainties;
- dirt shape systematics beyond the shared normalisation uncertainty;
- beam-off normalisation or shape systematics;
- a separately profiled overlay normalisation nuisance;
- an active luminosity/POT nuisance;
- cross-channel covariance for overlay multisims or background/signal detector
  variations;
- subtraction of finite MC statistics from multisim or detector covariance
  estimates; and
- configuration-driven multisim branch names, detector uncertainty cap, dirt
  uncertainty, or signal normalisation values.

## Relevant implementation locations

- Configuration parsing and validation:
  `HistFitModule::HistFitModule`, `ValidateChannelInputs`, and
  `ValidateDetVarCovarianceTransfers`
- Systematic construction and routing: `HistFitModule::Initialise`
- HistFactory nuisance attachment: `HistFitModule::BuildModelWorkspace`
- Covariance eigenmodes:
  `WriteCovarianceHistoSysVariations` and
  `WriteCovarianceHistoSysVariationsForBinRange`
- Multisim universes and covariance:
  `SystematicsUtil::createMultiSimUniverses` and
  `SystematicsUtil::covarianceMatrixFromMultisims`
- Detector matching and covariance:
  `SystematicsUtil::BuildDetVarCovariance` and
  `SystematicsUtil::covarianceMatrixFromDetVars`
- Optional CR/SR and Asimov paths:
  `BuildSplitRegionChannels`, `ReplaceDataWithAsimov`, and
  `WriteSRConstraintComparison`