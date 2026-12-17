# MARS Language Decision Record 009: Configuration and archive resolution keys for Climate DT generation 3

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
- `model_resolution` can only ever describe the nominal model resolution. Any other variation in how a simulation is set up would need yet another key.

#### 3. New keys `configuration` and `archive_resolution`

As option 2, but using the existing MARS key `configuration` in place of `model_resolution`. For generation 3 its values describe the nominal model resolution (`5km`, `10km`, `30km`); further values can be added in future through the code table.

Advantages:

- A dedicated `model_resolution` key is only justified if model resolution is an axis independent of all other aspects of the set-up. In practice a given run may combine several configurations and model resolutions, which `configuration` can capture in one key.
- More flexible for future changes, for example mixed atmosphere and ocean resolutions, added in a controlled and approved pathway via additions to the code table rather than new keys.
- `configuration` already exists in MARS (see [MARS-005](./MARS-005-CEMS-C3S-Hydrology.md)) and could be used in other DestinE data, harmonising the approach across datasets.

Disadvantages:

- Less descriptive than `model_resolution`. Users may mistake `archive_resolution` for the resolution the model is running at, which an explicit `model_resolution` key would have guarded against.

### Analysis

Option 1 was discarded: extending `model` with resolution information overloads the key beyond its definition, which is exactly the kind of reuse the constraint above rules out.

Options 2 and 3 both keep every key to one meaning, make the archive resolution explicit, and are contained to generation 3 data and beyond without altering generation 1 and 2. They differ only in the key used for the model set-up.

Option 3 is preferred. A separate `model_resolution` key would commit MARS to model resolution as an independent axis, whereas `configuration` covers model resolution now and other aspects of the simulation set-up later, through approved code table additions rather than new keys. Reusing an existing key also opens the way to a harmonised approach across DestinE and other ECMWF datasets. The loss of descriptiveness is mitigated through documentation of the `configuration` values and of the distinction between `configuration` and `archive_resolution`.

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

The meeting agreed to introduce new keys rather than extend `model` (option 2). In follow-up discussion with the stakeholders above this was refined to option 3, replacing `model_resolution` with the existing `configuration` key. The key names, values and defaults below apply to `generation=3` data onwards; generation 1 and 2 data are unchanged.

### `configuration`

The existing MARS key, introduced to the Climate DT namespace to identify the set-up of the simulation. For generation 3 its values give the nominal resolution of the model. This is a nominal value for the simulation as a whole; it does not encode the native grid of individual model components (for example the ocean grid). New values require DGOV approval and are added to the code table. Default value `5km` when not provided.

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

The defaults are `configuration=5km` and `archive_resolution=H1024`. Defaults can be made context driven by `configuration`, `generation` or other keys as needed via the metkit language file.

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
      <strong>"configuration": "5km",</strong>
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
- [MARS-005 CEMS and C3S hydrology data in MARS](./MARS-005-CEMS-C3S-Hydrology.md): introduces the `configuration` key to identify the version and set-up of a model, reused here.

## Consequences

- ecCodes: `configuration` and `archive_resolution` keys and their values in the Climate DT (`class=d1`) namespace, with `configuration` values maintained in a code table.
- metkit: new keys and enumerated values in the language file, `resolution` as an alias of `archive_resolution`, and defaults (`5km`, `H1024`), context driven where needed.
- FDB schema: updates splitting on `generation=3` versus `generation=1/2`, with the new keys and defaults (for example `configuration?<default>`) in the generation 3 branch.
- The `realization` key returns to its original meaning from generation 3.
- No changes to generation 1 and 2 data or to their `resolution` key.
- User documentation and the Climate DT data portfolio must describe the change of key name from `resolution` to `archive_resolution` across generations, as well as the addition of the `configuration` key.
- No MARS server or C client changes are needed: Climate DT data is FDB only and is accessed through metkit via the C++ client.

### Future use cases

Future Climate DT simulations may couple atmosphere and ocean components at different nominal model resolutions. In that case `configuration` values of a form similar to `5km_atm_10km_oce` (5 km atmosphere, 10 km ocean) could be added to the code table to distinguish them, without any new key. The same route is open to other aspects of the simulation set-up should they need to be distinguished. This is not envisaged for generation 3 and the value list above is deliberately limited to single nominal model resolutions.

The `configuration` key may also be adopted by other DestinE datasets with similar needs, giving a harmonised approach across the DestinE data portfolio.

## References

- [MARS design for support of additional model resolutions in Climate DT](https://ecmwf-my.sharepoint.com/:p:/g/personal/matthew_griffith_ecmwf_int/cQq6mIp8qRIUR5heryDheYAtEgUDPoagcQnBNI4NZwbkevfIiw), presentation by M. Griffith, 13 November 2026.

## Authors

- Matthew Griffith
