# MARS Language Decision Record 009: Model and archive resolution keys for Climate DT generation 3

[**Proposed** | ~~Accepted~~ | ~~Deprecated~~ | ~~Superseded by [ADR-XXX]~~]

## Last Updated

2026-12-17

## Context

### Background

Climate DT data is described by seven keys unique to this digital twin (`dataset`, `activity`, `experiment`, `generation`, `model`, `realization` and `resolution`) alongside standard MARS keys. For example, 2 m temperature for one activity and experiment in generation 2:

```
class=d1, dataset=climate-dt, activity=story-nudging, experiment=tplus2.0k,
generation=2, model=ifs-fesom, realization=1, resolution=high, expver=0001,
stream=clte, type=fc, date=20210706, time=0000, levtype=sfc, param=167
```

The `resolution` key describes the output (archive) resolution, not the model resolution. One model run at its native resolution (for example IFS at O2560 or ICON at R2B9, nominally 5 km) is interpolated to both a `high` HEALPix grid (H1024, or H512 for some simulations) and a `standard` HEALPix grid (H128). The request therefore says nothing about the nominal resolution of the model.

The same models are now also run at coarser nominal resolutions (10 km, and in future 30 km), for scientific interest as well as to provide uncertainty information for the primary 5 km "backbone" simulations. These runs share all metadata with the primary 5 km simulations. In generation 2 the `realization` key was reused as a quick fix to separate them (for example, 1 for 5 km; 2, 3 and 4 for 10 km). That key was intended to identify climate initial-condition perturbations of the primary realization, forming a climate ensemble, so the request alone does not tell a user any useful information about which run uses a nominal model resolution of 5 km and which uses a nomal model resolution of 10 km.

### Problem statement

The existing `model` and `resolution` keys are not sufficient to describe the several different model and archive resolutions which need to be run in a given Climate DT configuration with all other keys fixed. Generation 3 needs a DGOV-approved approach, under the constraint that the meaning of existing keys must not be overloaded or abused, as was done with `realization` in generation 2.

### Options Considered

#### 1. New values for the `model` key

The original proposal was to add resolution suffixes to the existing `model` values, for example `ifs-nemo-10km`, `ifs-fesom-30km` and `icon-10km`, with the unsuffixed values continuing to denote the highest resolution of the generation. A variant with a resolution label (`ifs-nemo-sr`, following the PRIMAVERA / HighResMIP `$model-HR` precedent) was also considered.

Advantages:

- Only new values for an existing key, so less intrusive to tooling and Climate DT workflows.
- The model resolution is readable directly from the request.

Disadvantages:

- The `model` key would carry two meanings, the model and its resolution, going beyond the original scope and definition of the key.
- The archive resolution would still be described only by the `high` / `standard` labels of the `resolution` key, which do not give information about the archive resolution and are not fixed across simulations.

#### 2. New keys `model_resolution` and `archive_resolution`

Introduce two new keys from `generation=3` onwards: `model_resolution` for the nominal model resolution and `archive_resolution` for the output HEALPix grid, the latter replacing `resolution`.

Advantages:

- Each key keeps a single, well-defined meaning; `model` continues to name the model only.
- Both the model and the archive resolution are explicit in the request, a long-standing request from the Climate DT team.
- The `realization` key returns to its original meaning.
- Defaults mean that requests which do not specify the new keys can continue to resolve to the backbone simulations.

Disadvantages:

- Two new keys to support in ecCodes, metkit, the FDB schema and user documentation.
- The `resolution` key is retired for generation 3, so documentation and tooling must handle the change of key name across generations.

### Analysis

Option 1 was discarded: extending `model` with resolution information overloads the key beyond its definition, which is exactly the kind of reuse the constraint above rules out.

Option 2 was agreed as it keeps every key to one meaning, makes both resolutions explicit, and is contained to generation 3 data and beyond without altering generation 1 and 2.

## Decision

A meeting was held on 13/11/2026 to present the problem and discuss the options with:

- Matthew Griffith (Lead; DestinE DGOV)
- Sebastien Villaume (DGOV)
- Robert Osinski (DGOV)
- Sebastian Milinski (Climate DT coordinator)
- Bojan Kasic (User Support)
- Alice Sartori Monteiro de Barros (User Support)
- Aina Gaya Avila (User Support)
- Simon Smart (MARS/FDB)
- Emanuele Danovaro (MARS/FDB)

Option 2 was agreed, with the key names, values and defaults below settled in follow-up discussion with the Climate DT group. The decision applies to `generation=3` data onwards; generation 1 and 2 data are unchanged.

### `model_resolution`

A new key giving the nominal resolution of the model. It is a nominal value for the simulation as a whole; it does not encode the native grid of individual model components (for example the ocean grid). Default value `5km` when not provided.

| Value | Note |
|:------|:-----|
| `5km` | Default. Primary "backbone" simulation (for example IFS at O2560, ICON at R2B9) |
| `10km` | |
| `30km` | |

### `archive_resolution`

A new key giving the HEALPix resolution of the archived output. It replaces the existing `resolution` key for generation 3; `resolution` will continue to be accepted as an alias of `archive_resolution` for backwards compatibility, but only with the new values below (the generation 1 and 2 values `high` and `standard` are not supported for generation 3). Default value `H1024` when not provided.

| Value | Note |
|:------|:-----|
| `H2048` | |
| `H1024` | Default. Corresponds to current `resolution=high` |
| `H512` | |
| `H256` | |
| `H128` | Corresponds to current `resolution=standard` |
| `H64` | |
| `H32` | |
| `H16` | |

### Defaults

The defaults are `model_resolution=5km` and `archive_resolution=H1024`. Defaults can be made context driven by `model_resolution`, `generation` or other keys as needed via the metkit language file.

### Example

MARS namespace for 2 m temperature from a 5 km run archived at H1024:

<pre><code>{
  "messages": [
    {
      "class": "d1",
      "dataset": "climate-dt",
      "activity": "story-nudging",
      "experiment": "tplus2.0k",
      "generation": 3,
      "model": "ifs-fesom",
      <strong>"model_resolution": "5km",</strong>
      <strong>"archive_resolution": "H1024",</strong>
      "realization": 1,
      "expver": "0001",
      "stream": "clte",
      "type": "fc",
      "date": 20210706,
      "time": 0000,
      "levtype": "sfc",
      "param": 167
    }
  ]
}
</code></pre>

### Related Decisions

- [MARS-001 MARS Model Keyword for DestinE ODEDT](./MARS-001-MARS-Model-Keyword-for-DestinE-ODEDT.md): establishes the `model` key as naming the model only, which this decision preserves.

## Consequences

- ecCodes: new `model_resolution` and `archive_resolution` keys and values in the Climate DT (`class=d1`) namespace.
- metkit: new keys and enumerated values in the language file, `resolution` as an alias of `archive_resolution`, and defaults (`5km`, `H1024`), context driven where needed.
- FDB schema: updates splitting on `generation=3` versus `generation=1/2`, with the new keys and defaults (for example `model_resolution?<default>`) in the generation 3 branch.
- The `realization` key returns to its original meaning from generation 3.
- No changes to generation 1 and 2 data or to their `resolution` key.
- User documentation and the Climate DT data portfolio must describe the change of key name from `resolution` to `archive_resolution` across generations, as well as the addition of the `model_resolution` key.
- No MARS server or C client changes are needed: Climate DT data is FDB only and is accessed through metkit via the C++ client.

### Future use cases

Future Climate DT simulations may couple atmosphere and ocean components at different nominal model resolutions. In that case `model_resolution` values of a form similar to `5km_atm_10km_oce` (5 km atmosphere, 10 km ocean) could be introduced to distinguish them. This is not envisaged for generation 3 and the value list above is deliberately limited to single nominal model resolutions.

## References

- [MARS design for support of additional model resolutions in Climate DT](https://ecmwf-my.sharepoint.com/:p:/g/personal/matthew_griffith_ecmwf_int/cQq6mIp8qRIUR5heryDheYAtEgUDPoagcQnBNI4NZwbkevfIiw), presentation by M. Griffith, 13 November 2026.

## Authors

- Matthew Griffith
