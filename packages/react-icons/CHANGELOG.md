## 2.0.348 (2026-12-09)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1316](https://github.com/microsoft/fluentui-system-icons/pull/1316))

## 2.0.347 (2026-11-18)

This release contains icon updates

## 2.0.346 (2026-11-13)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1309](https://github.com/microsoft/fluentui-system-icons/pull/1309))

### 🩹 Fixes

- **react-icons:** expose deprecated headless wrapIcon ([#1289](https://github.com/microsoft/fluentui-system-icons/pull/1289))

## 2.0.345 (2026-10-30)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1287](https://github.com/microsoft/fluentui-system-icons/pull/1287))
- **react-icons:** add localized icon variants ([#1261](https://github.com/microsoft/fluentui-system-icons/pull/1261))

### 🩹 Fixes

- **react-icons:** synchronize `assets/` metadata and validate SVG variants in CI, add 80+ icons RTL support ([#1280](https://github.com/microsoft/fluentui-system-icons/pull/1280))
- **react-icons:** generate RTL metadata for light icons ([#1262](https://github.com/microsoft/fluentui-system-icons/pull/1262))

## 2.0.344 (2026-10-09)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1267](https://github.com/microsoft/fluentui-system-icons/pull/1267))

## 2.0.343 (2026-09-25)

### 🚀 Features

- **reaction-icons:** add new and updated icons ([#1257](https://github.com/microsoft/fluentui-system-icons/pull/1257))

## 2.0.342 (2026-09-25)

### 🚀 Features

- **react-icons-atomic-webpack-loader:** add export-level atomization ([#1246](https://github.com/microsoft/fluentui-system-icons/pull/1246))

### 🩹 Fixes

- **react-icons:** avoid clipping font icon glyphs ([#1255](https://github.com/microsoft/fluentui-system-icons/pull/1255))

## 2.0.341 (2026-09-11)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1245](https://github.com/microsoft/fluentui-system-icons/pull/1245))

### 🩹 Fixes

- **react-icons:** export package metadata ([#1242](https://github.com/microsoft/fluentui-system-icons/pull/1242))

## 2.0.340 (2026-09-10)

### 🩹 Fixes

- **react-icons:** emit valid font-display descriptor ([#1237](https://github.com/microsoft/fluentui-system-icons/pull/1237))
- **react-icons-atomic-webpack-loader:** lower rspack peer floor to >=2.0.0 ([#1231](https://github.com/microsoft/fluentui-system-icons/pull/1231))
- **react-icons:** prevent synthetic bolding of font icons ([#1236](https://github.com/microsoft/fluentui-system-icons/pull/1236))
- **react-icons-font-subsetting-webpack-plugin:** detect duplicate installed instances ([#1234](https://github.com/microsoft/fluentui-system-icons/pull/1234))
- **react-icons-font-subsetting-webpack-plugin:** derive rspack runtime from chunks, support rspack 2.0.x ([#1230](https://github.com/microsoft/fluentui-system-icons/pull/1230))

## 2.0.339 (2026-08-26)

### 🚀 Features

- **react-icons-font-subsetting-webpack-plugin:** support rspack ([#1219](https://github.com/microsoft/fluentui-system-icons/pull/1219))

## 2.0.338 (2026-08-21)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1222](https://github.com/microsoft/fluentui-system-icons/pull/1222))

### 🩹 Fixes

- **react-icons:** render Light font icons ([#1217](https://github.com/microsoft/fluentui-system-icons/pull/1217))

## 2.0.337 (2026-08-13)

This release contains icon updates

## 2.0.336 (2026-08-12)

### 🚀 Features

- **react-icons:** ship native ESM output by default ([#1205](https://github.com/microsoft/fluentui-system-icons/pull/1205))

### 🩹 Fixes

- **react-icons:** reserve 1em box for font icons to prevent layout shift ([#1145](https://github.com/microsoft/fluentui-system-icons/pull/1145))

## 2.0.335 (2026-08-07)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1206](https://github.com/microsoft/fluentui-system-icons/pull/1206))
- **react-icons:** add opt-in native ESM build behind --enable-native-esm ([#1199](https://github.com/microsoft/fluentui-system-icons/pull/1199))

### 🩹 Fixes

- migrate SVGO v2 → v4 to restore Food icon fork handles ([#1187](https://github.com/microsoft/fluentui-system-icons/pull/1187))

## 2.0.334 (2026-07-24)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1181](https://github.com/microsoft/fluentui-system-icons/pull/1181))

### 🩹 Fixes

- **react-icons:** stop headless base CSS from overriding shared data-fui-icon styling ([#1172](https://github.com/microsoft/fluentui-system-icons/pull/1172))

## 2.0.333 (2026-07-10)

### 🚀 Features

- **assets:** add new and updated icons ([#1154](https://github.com/microsoft/fluentui-system-icons/pull/1154))
- **react-icons:** render data-fui-icon attribute on all icon factories ([#1144](https://github.com/microsoft/fluentui-system-icons/pull/1144))

### 🩹 Fixes

- **react-icons:** honor fontSize prop on resizable font icons (SVG/font parity) ([#1146](https://github.com/microsoft/fluentui-system-icons/pull/1146))
- **react-icons:** resolve [data-fui-icon-hidden] specificity ordering ([#1153](https://github.com/microsoft/fluentui-system-icons/pull/1153))

## 2.0.332 (2026-07-07)

### 🚀 Features

- **react-icons:** add idPrefix prop to scope Color variant SVG ids ([#1131](https://github.com/microsoft/fluentui-system-icons/pull/1131))
- **react-icons:** propagate `headless/` API to stable ([#1119](https://github.com/microsoft/fluentui-system-icons/pull/1119))

### 🩹 Fixes

- **bundle-size:** apply intended 1 kB threshold at repo root for compare-reports ([#1134](https://github.com/microsoft/fluentui-system-icons/pull/1134))

### 🔥 Performance

- **react-icons:** reuse canonical fonts instead of regenerating ([#1105](https://github.com/microsoft/fluentui-system-icons/pull/1105))

## 2.0.331 (2026-06-26)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1127](https://github.com/microsoft/fluentui-system-icons/pull/1127))
- **react-icons:** build geometry from @fluentui/svg-icons base ([#1102](https://github.com/microsoft/fluentui-system-icons/pull/1102))
- **react-icons-file-type:** implement v8 alternative for v9,modern ([#1095](https://github.com/microsoft/fluentui-system-icons/pull/1095))

## 2.0.330 (2026-06-12)

### 🚀 Features

- **svg-icons:** unify raw SVG processing with react-icons ([#1100](https://github.com/microsoft/fluentui-system-icons/pull/1100))

## 2.0.329 (2026-06-09)

This release contains icon updates

## 2.0.328 (2026-05-22)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1090](https://github.com/microsoft/fluentui-system-icons/pull/1090))

## 2.0.327 (2026-05-20)

### 🩹 Fixes

- **nx:** mark react-icons and react-native-icons as implicitly depending on importer ([#1088](https://github.com/microsoft/fluentui-system-icons/pull/1088))
- **react-icons:** replace dangerouslySetInnerHTML with structured SvgNode rendering for color icons ([#1078](https://github.com/microsoft/fluentui-system-icons/pull/1078))

## 2.0.326 (2026-05-08)

### 🩹 Fixes

- **release:** prevent cross-group version cascade to standalone packages ([#1072](https://github.com/microsoft/fluentui-system-icons/pull/1072))

## 2.0.325 (2026-04-24)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1068](https://github.com/microsoft/fluentui-system-icons/pull/1068))
- **react-icons-atomic-webpack-loader:** replace acorn parser with oxc-parser ([#1061](https://github.com/microsoft/fluentui-system-icons/pull/1061))
- **react-icons:** deprecate colored svg variants ([#1010](https://github.com/microsoft/fluentui-system-icons/pull/1010))

## 2.0.324 (2026-04-13)

### 🚀 Features

- **react-icons-atomic-webpack-loader:** implement build-transform webpack loader ([#1048](https://github.com/microsoft/fluentui-system-icons/pull/1048))

## 2.0.323 (2026-03-27)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1028](https://github.com/microsoft/fluentui-system-icons/pull/1028))
- **react-icons-svg-sprite-subsetting-webpack-plugin:** implement svg sprite subsetting for react-icons `/svg-sprite/*` api ([#1016](https://github.com/microsoft/fluentui-system-icons/pull/1016))

## 2.0.322 (2026-03-24)

### 🚀 Features

- **react-icons:** add new icons ([#1023](https://github.com/microsoft/fluentui-system-icons/pull/1023))

## 2.0.321 (2026-03-13)

### 🚀 Features

- **react-icons:** add new and updated icons ([#1008](https://github.com/microsoft/fluentui-system-icons/pull/1008))
- **react-icons:** enable griffel `makeStaticStyles` AOT for font icons ([#1006](https://github.com/microsoft/fluentui-system-icons/pull/1006))

## 2.0.320 (2026-02-27)

### 🚀 Features

- **react-icons:** add new and updated icons ([#997](https://github.com/microsoft/fluentui-system-icons/pull/997))

### 🩹 Fixes

- **react-icons:** generate fixed number of chunks to make chunking indices deterministic ([#992](https://github.com/microsoft/fluentui-system-icons/pull/992))

## 2.0.319 (2026-02-13)

### 🚀 Features

- **react-icons:** expand /utils api endpoint with additional utils to completely streamline build transforms to atomic imports ([#975](https://github.com/microsoft/fluentui-system-icons/pull/975))

### 🩹 Fixes

- **react-icons:** properly resolve atoms grouppings if icon contains style variant as part of its name ([#955](https://github.com/microsoft/fluentui-system-icons/pull/955))

## 2.0.318 (2026-02-02)

### 🚀 Features

- **react-icons:** introduce granular export maps for svg utils ([#953](https://github.com/microsoft/fluentui-system-icons/pull/953))

### 🩹 Fixes

- TextColor icon classification to support theme colors ([#963](https://github.com/microsoft/fluentui-system-icons/pull/963))

## 2.0.317 (2026-01-21)

### 🚀 Features

- **react-icons:** add export map for svg atoms imports to support old TypeScript 'moduleResolution:node' setting ([#944](https://github.com/microsoft/fluentui-system-icons/pull/944))
- **react-icons:** add base `fui-Icon` className to SVG icons ([#923](https://github.com/microsoft/fluentui-system-icons/pull/923))

### 🩹 Fixes

- **react-icons:** properly group icon names to which name clashes with style variant ([#943](https://github.com/microsoft/fluentui-system-icons/pull/943))

## 2.0.316 (2025-12-05)

This release contains icon updates

## 2.0.315 (2025-11-18)

This release contains icon updates

## 2.0.314 (2025-11-12)

### 🚀 Features

- **react-icons:** add atomic imports public api per icons kind/module ([#888](https://github.com/microsoft/fluentui-system-icons/pull/888))
- **react-icons:** implement deteministic chunking with alphabetical locality ([#911](https://github.com/microsoft/fluentui-system-icons/pull/911))

## 2.0.313 (2025-10-27)

This release contains icon updates

## 2.0.312 (2025-10-10)

This release contains icon updates

## 2.0.311 (2025-09-26)

### 🚀 Features

- **react-icons:** add React 19 support ([#895](https://github.com/microsoft/fluentui-system-icons/pull/895))

## 2.0.310 (2025-09-15)

This release contains icon updates

## 2.0.309 (2025-08-29)

This release contains icon updates

## 2.0.308 (2025-08-22)

This release contains icon updates

## 2.0.307 (2025-07-25)

### 🚀 Features

- **react-icons:** use babel only to process griffel modules \*.styles.js ([#869](https://github.com/microsoft/fluentui-system-icons/pull/869))
- **react-icons:** improve .d.ts performance and emit time. introduce FluentFontIcon prop as public api ([#866](https://github.com/microsoft/fluentui-system-icons/pull/866))
- **react-icons:** enable griffel unprocessed (styles.raw.js) output for production assets ([#858](https://github.com/microsoft/fluentui-system-icons/pull/858))

### 🩹 Fixes

- **react-icons:** fix react rules of hook violations ([#874](https://github.com/microsoft/fluentui-system-icons/pull/874))
- **react-icons:** normalize chunk PURE annotation generation ([#863](https://github.com/microsoft/fluentui-system-icons/pull/863))
- **react-icons:** make font svg generation deterministic ([#862](https://github.com/microsoft/fluentui-system-icons/pull/862))
