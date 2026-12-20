# awesome-arkui

ArkUI learning path from declarative views to device builds.

**Developer preview · MIT**

## Choose a starting point

- [ArkUI overview](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkui-overview) — Start with the declarative model for a state-driven list.
- [ArkTS](https://developer.huawei.com/consumer/en/arkts/) — Learn typed component state before moving data into a shared model.
- [OpenHarmony UI engine](https://github.com/openharmony/arkui_ace_engine) — Trace a layout issue in implementation code after isolating it in a small page.
- [Samples](https://github.com/openharmony/applications_app_samples) — Compare sample manifests and target SDKs before importing an example.

## Try it

Create a list of three favorite places in ArkTS. Toggle the second row, reorder the list and confirm the favorite stays with its ID. Repeat with large system type and check the location name stays readable.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'ArkUI overview'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
