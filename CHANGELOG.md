# Change log

The `next` version of 6.0 is now available. Planned release date is February 2027.

![Current build version](https://img.shields.io/npm/v/@arcgis/core/next?label=Current%20build)

## Map components updates

### More flexible Popup docking

The [arcgis-popup](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/) component can now dock in view component [slots](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#slots) alongside other slotted content for a more coordinated layout that reduces obstruction from popup. Configure docking directly in HTML and define breakpoints to automatically adjust docking behavior based on the size of the view component. Some of the new attributes that can be used for docking are `dock-slot`, `dock-breakpoint-slot`, and `dock-breakpoint-width`. See [popup docking breaking changes](#popup-docking-breaking-changes) for more details.

The following examples dock the popup at the top right and hide the dock action:

**Before with `dockOptions`:**
```html
<arcgis-map>
  <arcgis-popup slot="popup" dock-enabled></arcgis-popup>
</arcgis-map>
<script type="module">
  const popupElement = document.querySelector("arcgis-popup");
  popupElement.dockOptions = {
    position: "top-right",
    buttonEnabled: false,
    breakpoint: false
  };
</script>
```

**With new attributes:**
```html
<arcgis-map>
  <!-- set the slot to dock the popup in the top-right corner -->
  <arcgis-popup slot="top-end" hide-dock-action></arcgis-popup>
</arcgis-map>
```

## Bug fixes and enhancements

- BUG-000179993: Fixed an issue where [ClassBreaksRenderer](https://developers.arcgis.com/javascript/latest/references/core/renderers/ClassBreaksRenderer/) did not consistently match the first class break when ranges overlapped, including when only `classMaxValue` was specified.
- BUG-000189133: Fixed an issue that caused a console error when an [`arcgis-feature`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/) component's selected feature came from a service that does not support attachments and its popup template used [`AttachmentsContent`](https://developers.arcgis.com/javascript/latest/references/core/popup/content/AttachmentsContent/).
- Enhanced the `attributionMode` on [Map](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map#attributionMode), [Scene](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-scene#attributionMode), and [Link Chart](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-link-chart#attributionMode) components to respect the Calcite `color-scheme` setting, ensuring consistent theming across your application.

## Breaking Changes

With semantic versioning, 6.0 is a major release and includes breaking changes. Before upgrading to a new major version of the SDK, we recommend thoroughly reviewing the breaking changes in this section. For more information, see the [FAQ on how breaking changes are managed](https://developers.arcgis.com/javascript/latest/faq/#how-are-breaking-changes-managed).

### Map components breaking changes

- The `popup` slot has been removed from `arcgis-map`, `arcgis-scene`, and `arcgis-link-chart`. Remove `slot="popup"` to use the default (unnamed) slot for an anchored popup, or use a named position such as `top-right` to dock it. The [`remove-view-popup-slot` codemod](https://www.npmjs.com/package/@arcgis/codemod#remove-the-view-popup-slot) automates supported JSX and HTML changes.
- The `arcgis-popup` component no longer automatically shows or hides action labels when the component changes size. To control labels on slotted Calcite actions, set each action's `textEnabled` property. For actions in [`allActions`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#allActions), [`actions`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#actions), or [`defaultActions`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#defaultActions), set each action's [`textDisabled`](https://developers.arcgis.com/javascript/latest/references/core/support/actions/ActionBase/#textDisabled) property: `true` hides the label and `false` shows it.
- The `arcgis-popup` component no longer automatically resizes when the view component size changes. Use a [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) to watch the view component's size and adjust the `arcgis-popup` component's size using the [new CSS variables](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#styles).
- [`next()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#next), [`previous()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#previous), [`clear()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#clear), and [`close()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#close) methods on the `arcgis-features` component now return `void`. Remove any promise chaining.
- Translation overrides use the updated keys for the `arcgis-features` component, including `browseAggregatedFeatures` in place of `browseClusteredFeatures`.
- [`nextMedia()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/#nextMedia), [`previousMedia()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/#previousMedia), and [`setActiveMedia()`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/#setActiveMedia) on the `arcgis-feature` component are now synchronous and return `void`. Remove any promise chaining.
- The `attributionMode` property on [`arcgis-map`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#attributionMode), [`arcgis-scene`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-scene/#attributionMode), [`arcgis-link-chart`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-link-chart/#attributionMode), and [`arcgis-video`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-video/#attributionMode) now defaults to `"auto"`, matching the CSS `color-scheme` (when defined).
- Area Measurement 2D and Distance Measurement 2D now share [the view's snapping options](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/ViewOptions/#snapping). Replace `measurement.snappingOptions` on either component, or `analysisView.snappingOptions` on either 2D analysis view, with `view.options.snapping`.

#### Popup docking breaking changes

In version 6.0, named [view component slots](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#slots) replace the previous popup docking API.

| Previous API | Migration |
| --- | --- |
| `dockEnabled` | Assign the popup to a named view component slot, such as `top-right`, to dock it. Omit `slot` to anchor it in the default (unnamed) slot. |
| `dockOptions.position` | Set [dockSlot](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#dockSlot) to choose the manual docking action destination. |
| `dockOptions.buttonEnabled: false` | Set [hideDockAction](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#hideDockAction) to hide the dock action. |
| `dockBreakpoint` or `dockOptions.breakpoint` | Set [dockBreakpointWidth](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#dockBreakpointWidth) to the view width in pixels and [dockBreakpointSlot](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#dockBreakpointSlot) to the docking destination at or below that width. |
| `dockOptions.breakpoint: false` | Set [dockBreakpointDisabled](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#dockBreakpointDisabled) to disable responsive docking. |
| `currentDockPosition` | Inspect the popup's `slot` property. For forwarded popups, inspect the outer forwarding slot instead; the popup's own slot assignment is preserved. |

**Examples**

This popup starts anchored to the selected feature, uses `top-start` when manually docked using the dock action, and docks at `top` when the view is 600 pixels wide or less:

```html
<arcgis-map>
    <arcgis-popup dock-slot="top-start" dock-breakpoint-slot="top" dock-breakpoint-width="600"></arcgis-popup>
</arcgis-map>
```

This popup starts docked in `top-start` with the dock action hidden. Responsive breakpoint-based docking remains enabled:

```html
<arcgis-map>
    <arcgis-popup slot="top-start" hide-dock-action></arcgis-popup>
</arcgis-map>
```

#### Updating from `-next` components

The `-next` components have been removed. Their implementations are now used by the corresponding standard components: [Basemap Layer List](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-basemap-layer-list/), [Catalog Layer List](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-catalog-layer-list/), [Coordinate Conversion](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-coordinate-conversion/), [Feature](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/), [Features](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/), and [Layer List](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-layer-list/). Applications that did not use the `-next` components should not need code changes, except to replace deprecated APIs. See the chart below for the removed deprecated APIs.

If your application uses the `-next` components, the following codemods are available for updating them:

- The `features-next-to-features` codemod in [@arcgis/codemod](https://www.npmjs.com/package/@arcgis/codemod#rename-features-next) automates supported component renames. See the package documentation for usage and manual migration requirements. Replace `arcgis-features-next` tags, imports, and selectors with `arcgis-features`, and replace `ArcgisFeaturesNext` types with `ArcgisFeatures`.
- To update static `arcgis-feature-next` references, run `npx @arcgis/codemod run feature-next-to-feature`.
- Run `npx @arcgis/codemod run rename-next-list-components` to update component tags, imports, and public TypeScript symbols.

Review React wrappers and their event handlers, dynamic references, CSS selectors, `viewModel` access, and media-method promise chaining manually.

The following components, methods, properties and events have been removed from the API:

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `arcgis-basemap-layer-list-next` component | Use [`arcgis-basemap-layer-list`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-basemap-layer-list/) instead. | N/A |
| `arcgis-catalog-layer-list-next` component | Use [`arcgis-catalog-layer-list`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-catalog-layer-list/) instead. | N/A |
| `arcgis-coordinate-conversion` `expanded` property | No alternate option available. | 5.1 |
| `arcgis-coordinate-conversion` `hideCaptureButton` property | Use [`hideCaptureSection`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-coordinate-conversion/#hideCaptureSection) instead. | 5.1 |
| `arcgis-coordinate-conversion` `hideExpandButton` property | No alternate option available. | 5.1 |
| `arcgis-coordinate-conversion` `hideInputButton` property | Use [`hideInputSection`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-coordinate-conversion/#hideInputSection) instead. | 5.1 |
| `arcgis-coordinate-conversion` `orientation` property | No alternate option available. | N/A |
| `arcgis-coordinate-conversion-next` component | Use [`arcgis-coordinate-conversion`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-coordinate-conversion/) instead. Remove `-next` from tags and imports. | N/A |
| `arcgis-feature` `viewModel` property | Use the supported properties and methods directly on [`arcgis-feature`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/) instead. | 5.1 |
| `arcgis-feature-next` component | Use [`arcgis-feature`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-feature/) instead. | N/A |
| `arcgis-features` `featureViewModelAbilities` property | Use the `hideAttachmentsContent`, `hideContent`, `hideCustomContent`, `hideExpressionContent`, `hideFieldsContent`, `hideMediaContent`, `hideRelationshipContent`, `hideTextContent`, or `hideUtilityNetworkContent` properties directly on [`arcgis-features`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/) instead. | N/A |
| `arcgis-features` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#defaultActionsDisabled) instead. | N/A |
| `arcgis-features` `promises` property and `fetchFeatures()` method | Use `fetchPopupFeatures()` on the [Map](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#fetchPopupFeatures), [Scene](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-scene/#fetchPopupFeatures), or [Link Chart](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-link-chart/#fetchPopupFeatures) component, then assign the returned graphics to [`features`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#features) | 5.1 |
| `arcgis-features` `triggerAction()` method | Handle user interaction with actions through [`arcgisTriggerAction`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/#event-arcgisTriggerAction). | 5.1 |
| `arcgis-features` `viewModel` property | Use the supported properties and methods directly on [`arcgis-features`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/) instead. | 5.1 |
| `arcgis-features-next` component | Use [`arcgis-features`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-features/) instead. | N/A |
| `arcgis-layer-list-next` component | Use [`arcgis-layer-list`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-layer-list/) instead. | N/A |
| `arcgis-popup` `dockOptions` property | Use `slot` attributes to control the docking placement of the popup component instead. | N/A |
| `arcgis-popup` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-popup/#defaultActionsDisabled) instead. | N/A |
| `arcgis-scale-range-slider` component | Use [`arcgis-slider-scale-range`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-slider-scale-range/) instead.                                                          | 5.1 |
| `arcgis-slider-scale-range` `LowerCaseRegion` type | Use [`Region`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-slider-scale-range/#Region) instead. | 5.2 |
| `arcgis-slider-scale-range` `SupportedRegion` type | Use [`Region \| Uppercase<Region>`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-slider-scale-range/#Region) instead. | 5.2 |
| `arcgis-slider-scale-range` `UpperCaseRegion` type | Use [`Uppercase<Region>`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-slider-scale-range/#Region) instead. | 5.2 |
| `arcgis-swipe` `leadingLayers` property | Use [`startLayers`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-swipe/#startLayers) instead.                                                                       | 5.0 |
| `arcgis-swipe` `swipePosition` property | Use [`position`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-swipe/#position) instead.                                                                             | 5.0 |
| `arcgis-swipe` `trailingLayers` property | Use [`endLayers`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-swipe/#endLayers) instead.                                                                          | 5.0 |
| `arcgis-table-list-next` component | Use [`arcgis-table-list`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-table-list/) instead. | 5.2 |
| `arcgis-utility-network-trace-analysis` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-trace-analysis/#defaultActionsDisabled) instead. | N/A |
| `arcgis-utility-network-trace-elements-result-item` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-trace-elements-result-item/#defaultActionsDisabled) instead. | N/A |
| `arcgis-utility-network-trace-inputs` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-trace-inputs/#defaultActionsDisabled) instead. | N/A |
| `arcgis-utility-network-trace-results` `includeDefaultActionsDisabled` property | Use [`defaultActionsDisabled`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-trace-results/#defaultActionsDisabled) instead. | N/A |
| `arcgis-utility-network-validate-topology` component | Use the [Utility Network Validate Network Topology component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-validate-network-topology/) instead. See [migration guidance](https://developers.arcgis.com/javascript/latest/utility-network/editing-utility-networks/#migrate-from-the-legacy-topology-validation-apis). | 5.1 |
| `arcgis-value-picker-legacy` component | Use the [Value Picker component](https://developers.arcgis.com/javascript/latest/references/common-components/components/arcgis-value-picker/) and its label, slider, combobox, or collection subcomponents instead. | 5.1 |

### Charts components breaking changes

The following components, methods, properties and events have been removed from the API:

##### From `arcgis-chart` component

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `animationEnabled` property | Use [`animationsEnabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#animationsEnabled) instead. | 5.2 |
| `disableInteractions` property | Use [`interactionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#interactionsDisabled) instead. | 5.1 |
| `disableTogglingLegendItems` property| Use [`legendInteractionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#legendInteractionsDisabled) instead. | 5.2 |
| `enableResponsiveFeatures` property | No alternate option available. | 5.1 |
| `filterByExtent` property | Use [`filterByViewExtent`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#filterByViewExtent) instead. | 5.1 |
| `hideEmptySeries` property | Use [`showEmptySeries`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#showEmptySeries) instead. | 5.1 |
| `hideLicenseWatermark` property | No alternate option available. | 5.1 |
| `ignoreSmoothRenderingLimit` property | No alternate option available. | 5.1 |
| `layerFieldsChangePolicy` property | No alternate option available. | 5.1 |
| `layerFilterChangePolicy` property | No alternate option available. | 5.1 |
| `layerRendererChangePolicy` property | No alternate option available. | 5.1 |
| `legendPosition` property | Use [`legendPosition`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/bar-chart-model/bar-chart-model/#legendPosition) property on the charts model instead. | 5.0 |
| `loaderColors` property | Use [`calciteThemingCSSVariables`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#calciteThemingCSSVariables) instead. | 5.1 |
| `replaceNoValueCategoryWithZero` property | Use [`hideZeroCountCategories`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#hideZeroCountCategories) instead. | 5.1 |
| `rotation` property| Use [`rotated`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/bar-chart-model/bar-chart-model/#rotated) property on the charts model or [`rotated`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#rotated) property instead. | 5.0 |
| `showLicenseWatermark` property | No alternate option available. | 5.2 |
| `showUIMessages` property | Use [`hideUIMessages`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#hideUIMessages) instead. | 5.1 |
| `syncSelectionsBetweenChartAndLayerViewPolicy` property | Use [`syncViewSelection`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#syncViewSelection) instead. | 5.1 |
| `syncViewTimeZoneInclusionList` property | Use [`syncViewTimeZone`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#syncViewTimeZone) | 5.1 |
| `togglingLegendItemsDisabled` property | Use [`legendInteractionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#legendInteractionsDisabled) instead. | 5.2 |
| `useAnimatedCharts` property | Use [`animationsEnabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#animationsEnabled) instead. | 5.2 |
| `errorAlert` method | No alternate option available. | 5.1 |
| `arcgisUpdateComplete` event | Use [`arcgisRenderingComplete`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-chart/#event-arcgisRenderingComplete) instead. | 5.2 |
| `featureIndex` property | Use [`featureIndex`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/gauge-model/gauge-model/#featureIndex) property on the charts model instead. | 5.0 |
| `arcgisNoRenderPropChange` event | No alternate option available. | 6.0 |

##### From `arcgis-charts-action-bar` component

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `clearSelectionToggle` property | Use [`clearSelectionActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#clearSelectionActive) instead. | 5.2 |
| `disableCSVExportForChartTypes` property | Use [`csvExportExclusionList`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#csvExportExclusionList) instead. | 5.2 |
| `editChartState` property |  Use [`editChartEnabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#editChartEnabled) instead. | 5.2 |
| `exportActionState` property | Use [`exportActionDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#exportActionDisabled) instead. | 5.2 |
| `exportAsCSVState` property | Use [`exportAsCSVDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#exportAsCSVDisabled) instead. | 5.2 |
| `exportAsImageState` property | Use [`exportAsImageDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#exportAsImageDisabled) instead. | 5.2 |
| `filterByExtentState` property | Use [`filterByViewExtentDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#filterByViewExtentDisabled) instead. | 5.2 |
| `filterByExtentTitle` property | Use [`filterByViewExtentTitle`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#filterByViewExtentTitle) instead. | 5.2 |
| `filterByExtentToggle` property | Use [`filterByViewExtentActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#filterByViewExtentActive) instead. | 5.2 |
| `filterBySelectionState` property | Use [`filterBySelectionDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#filterBySelectionDisabled) instead. | 5.2 |
| `filterBySelectionToggle` property | Use [`filterBySelectionActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#filterBySelectionActive) instead. | 5.2 |
| `fullExtentState` property | Use [`fullExtentDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#fullExtentDisabled) instead. | 5.2 |
| `fullExtentToggle` property | Use [`fullExtentActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#fullExtentActive) instead. | 5.2 |
| `legendState` property | Use [`legendDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#legendDisabled) instead. | 5.2 |
| `legendToggle` property | Use [`legendActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#legendActive) instead. | 5.2 |
| `rotateChartState` property | Use [`rotateChartDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#rotateChartDisabled) instead. | 5.2 |
| `rotateChartToggle` property | Use [`rotateChartActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#rotateChartActive) instead. | 5.2 |
| `selectionState` property | Use [`selectionDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#selectionDisabled) instead. | 5.2 |
| `switchSelectionState` property | Use [`switchSelectionDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#switchSelectionDisabled) instead. | 5.2 |
| `switchSelectionToggle` property | Use [`switchSelectionActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#switchSelectionActive) instead. | 5.2 |
| `zoomState` property | Use [`zoomDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#zoomDisabled) instead. | 5.2 |
| `zoomToggle` property | Use [`zoomActive`](https://developers.arcgis.com/javascript/latest/references/charts-components/components/arcgis-charts-action-bar/#zoomActive) instead. | 5.2 |

##### From `charts-rendering`

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `ChartOptions.allowUsingObjectIdStat` property | No alternate option available. | 5.2 |
| `ChartOptions.autoRecreateChart` property | No alternate option available. | 5.2 |
| `ChartOptions.chartWillRender` property | No alternate option available. | 5.2 |
| `ChartOptions.createMessage` property | No alternate option available. | 5.2 |
| `ChartOptions.dataUpdated` property | No alternate option available. | 5.1 |
| `ChartOptions.disableInteractions` property | Use [`ChartOptions.interactionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/chart-rendering/common/interfaces/#ChartOptions-interactionsDisabled) instead. | 5.1 |
| `ChartOptions.disableTogglingLegendItems` property | Use [`ChartOptions.legendInteractionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/chart-rendering/common/interfaces/#ChartOptions-legendInteractionsDisabled) instead. | 5.2 |
| `ChartOptions.hideEmptySeries` property | Use [`ChartOptions.showEmptySeries`](https://developers.arcgis.com/javascript/latest/references/charts-components/chart-rendering/common/interfaces/#ChartOptions-showEmptySeries) instead. | 5.1 |
| `ChartOptions.hideLoaderAnimation` property | No alternate option available. | 5.2 |
| `ChartOptions.hideZeroCountCategories` property | No alternate option available. | 5.2 |
| `ChartOptions.ignoreSmoothRenderingLimit` property | No alternate option available. | 5.1 |
| `ChartOptions.loaderColors` property | No alternate option available. | 5.1 |
| `ChartOptions.nullAsValid` property | No alternate option available. | 5.2 |
| `ChartOptions.replaceNoValueCategoryWithZero` property | No alternate option available. | 5.1 |
| `ChartOptions.returnFeaturesExtent` property | No alternate option available. | 5.2 |
| `ChartOptions.runtimeDataFilters` property | No alternate option available. | 5.2 |
| `ChartOptions.showUIMessages` property | No alternate option available. | 5.1 |
| `ChartOptions.syncViewTimeZone` property | No alternate option available. | 5.2 |
| `ChartOptions.togglingLegendItemsDisabled` property | Use [`ChartOptions.legendInteractionsDisabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/chart-rendering/common/interfaces/#ChartOptions-legendInteractionsDisabled) instead. | 5.2 |
| `ChartOptions.usePopupTemplateFieldsInfo` property | Use [`ChartOptions.popupTemplateFieldInfosEnabled`](https://developers.arcgis.com/javascript/latest/references/charts-components/chart-rendering/common/interfaces/#ChartOptions-popupTemplateFieldInfosEnabled) instead. | 5.1 |

##### From `interfaces`

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `SupportedLayer` interface | Use [`ChartLayer`](https://developers.arcgis.com/javascript/latest/references/charts-components/interfaces/#ChartLayer) or [`ChartLayerInput`](https://developers.arcgis.com/javascript/latest/references/charts-components/interfaces/#ChartLayerInput) instead. | 5.2 |
| `SupportedRasterLayer` interface | Use [`ChartLayerInput`](https://developers.arcgis.com/javascript/latest/references/charts-components/interfaces/#ChartLayerInput) instead. | 5.2 |
| `ValidationStatus` interface | No alternate option available. | 5.1 |

##### From `model`

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `getTooltipReverseColor()` method | Use [`getGuideTooltipReverseColor()`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/mixins/model-with-guides/#getGuideTooltipReverseColor) method instead. | 5.2 |
| `setTooltipReverseColor()` method | Use [`setGuideTooltipReverseColor()`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/mixins/model-with-guides/#setGuideTooltipReverseColor) method instead. | 5.2 |
| `setMarkerVisible()` method | Use [`setMarkersVisible()`](https://developers.arcgis.com/javascript/latest/references/charts-components/model/mixins/model-with-line-marker-styling/#setMarkersVisible) method instead. | 5.2 |

##### From `spec`

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `RESTFontDecoration` variable | No alternate option available. | 5.1 |
| `RESTFontStyle` variable | No alternate option available. | 5.1 |
| `RESTFontWeight` variable | No alternate option available. | 5.1 |
| `RESTHorizontalAlignment` variable | No alternate option available. | 5.1 |
| `RESTUnits` variable | No alternate option available. | 5.1 |
| `RESTVerticalAlignment` variable | No alternate option available. | 5.1 |
| `WebChartNullCategory.symbol` property | Use [`WebChartNullCategory.fillSymbol`](https://developers.arcgis.com/javascript/latest/references/charts-components/spec/web-chart/#WebChartNullCategory-fillSymbol) instead. | 5.1 |
| `WebChartTemporalBinningExtras.outTimeZone` property | Set the `timeZone` property on the date axis [`valueFormat.intlOptions`](https://developers.arcgis.com/javascript/latest/references/charts-components/spec/web-chart/#DateTimeFormatOptions-intlOptions) instead. | 5.1 |

##### From `utils`

| Component/Property/Method/Event | Alternate option | Version deprecated |
| --- | --- | --- |
| `validateWebChart()` function | No alternate option available. | 5.1 |
| `validateWebChartSync()` function | No alternate option available. | 5.1 |
| `ChartElementLimit.maxBoxPlotOutlierLimit` property | Use [`ChartElementLimit.boxPlot.outliers`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxPlotSeriesCount` property | Use [`ChartElementLimit.boxPlot.series`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxThreePlusSeriesCountPerSeries` property | No direct replacement. Use [`ChartElementLimit.boxPlot.categories`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) or [`ChartElementLimit.boxPlot.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxThreePlusSeriesCountTotal` property | Use [`ChartElementLimit.boxPlot.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxTwoSeriesCountPerSeries` property | No direct replacement. Use [`ChartElementLimit.boxPlot.categories`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) or [`ChartElementLimit.boxPlot.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxTwoSeriesCountTotal` property | Use [`ChartElementLimit.boxPlot.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxBoxUniqueSeriesCountTotal` property | Use [`ChartElementLimit.boxPlot.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-boxPlot) instead. | 5.2 |
| `ChartElementLimit.maxCategoryCount` property | Use [`ChartElementLimit.serialChart.categories`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxGaugeByFeaturesLimit` property | Use [`ChartElementLimit.gauge.features`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-gauge) instead. | 5.2 |
| `ChartElementLimit.maxHeatChartCellLimit` property | Use [`ChartElementLimit.heatChart.cells`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-heatChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarChartSeriesCount` property | Use [`ChartElementLimit.serialChart.series`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarThreePlusSeriesCountPerSeries` property | No direct replacement. Use [`ChartElementLimit.serialChart.categories`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) or [`ChartElementLimit.serialChart.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarThreePlusSeriesCountTotal` property | Use [`ChartElementLimit.serialChart.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarTwoSeriesCountPerSeries` property | No direct replacement. Use [`ChartElementLimit.serialChart.categories`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) or [`ChartElementLimit.serialChart.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarTwoSeriesCountTotal` property | Use [`ChartElementLimit.serialChart.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
| `ChartElementLimit.maxRadarUniqueSeriesCountTotal` property | Use [`ChartElementLimit.serialChart.elements`](https://developers.arcgis.com/javascript/latest/references/charts-components/utils/defaults/interfaces/#ChartElementLimit-serialChart) instead. | 5.2 |
### Common components breaking changes

TBD


### Coding components breaking changes

TBD

### AI components breaking changes

TBD

### Core API breaking changes

- The global TypeScript namespace `__esri` and its `@arcgis/core/interfaces.d.ts` file were removed. Import types directly from their `@arcgis/core` modules. See [TypeScript import changes](https://developers.arcgis.com/javascript/latest/v5-0/#typescript-import-changes) for examples. If your app has some usages remaining, refactor using a previous version of the codemod: `npx @arcgis/codemod@5.2 run refactor-out-esri-namespace`.
- Service-backed layers, such as [FeatureLayer](https://developers.arcgis.com/javascript/latest/references/core/layers/FeatureLayer), now fetch z or m values required for rendering or labeling, even if [returnZ](https://developers.arcgis.com/javascript/latest/references/core/layers/FeatureLayer#returnZ) or [returnM](https://developers.arcgis.com/javascript/latest/references/core/layers/FeatureLayer#returnM) is explicitly set to `false`.
- The [`attributionMode`](https://developers.arcgis.com/javascript/latest/references/core/views/DOMContainer/#attributionMode) property now defaults to `"auto"`, matching the CSS `color-scheme` (when defined).


The following classes, methods, properties and events were previously deprecated and have now been removed from the API:

| Class/Property/Method/Event                              | Alternate option                                                                                                                                                                                                                                         | Version deprecated |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| `ParquetLayer.urls` property | Use [`data`](https://developers.arcgis.com/javascript/latest/references/core/layers/ParquetLayer/#data) with [`ParquetFilesData`](https://developers.arcgis.com/javascript/latest/references/core/layers/support/ParquetFilesData/) instead. | 5.1 |
| `DirectionalPad` widget and its `VisibleElements` support class | Use the [Directional Pad component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-directional-pad/) instead. | 4.32      |
| `DirectionalPadViewModel` and associated public types (`DirectionalPadProperties`, `DirectionalPadViewModelProperties`, `DirectionalPadViewModelState`, `DirectionalPadAngle`, and `Vector`) | Use the [Directional Pad component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-directional-pad/) instead. | 5.2 |
| `esri/core/popup/content` module | Import popup content types from their individual modules, such as [TextContent](https://developers.arcgis.com/javascript/latest/references/core/popup/content/TextContent/). | 5.2 |
| `views/interactive/sketch/SketchLabelOptions` and `SketchLabelOptionsProperties` | Use [`LabelOptions` and `LabelOptionsProperties`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/LabelOptions/) instead. | 5.2 |
| `views/interactive/sketch/SketchTooltipOptions` and `SketchTooltipOptionsProperties` | Use [`TooltipOptions` and `TooltipOptionsProperties`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/TooltipOptions/) instead. | 5.2 |
| `views/interactive/sketch/SketchTooltipVisibleElements` | Use [`TooltipVisibleElements`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/TooltipVisibleElements/) instead. | 5.2 |
| `views/interactive/sketch/SketchValueOptions` and `SketchValueOptionsProperties` | Use [`ValueOptions` and `ValueOptionsProperties`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/ValueOptions/) instead. | 5.2 |
| `views/interactive/sketch/Units` | Import [`Units`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/support/Units/) from `views/interactive/support/Units` instead. | 5.2 |
| `views/interactive/snapping/SnappingOptions` and `SnappingOptionsProperties` | Import [`SnappingOptions` and `SnappingOptionsProperties`](https://developers.arcgis.com/javascript/latest/references/core/views/interactive/options/SnappingOptions/) from `views/interactive/options/SnappingOptions` instead. | 5.2 |
| `esri/widgets/Track` and `TrackEvents`                   | Use the [Track component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-track/) instead.                                                                                                                                                | 4.32               |
| `esri/widgets/Track/TrackViewModel` and `TrackViewModelEvents` | Use the [Track component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-track/) instead.                                                                                                                                        | 5.1                |
| `TrackViewModelProperties`, `TrackViewModelState`, `TrackViewModelTrackEvent`, `TrackViewModelTrackErrorEvent`, and `PositionFilterFunction` | Use the [Track component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-track/) and its corresponding properties, state, and events instead. | 5.2 |
| `UtilityNetworkValidateTopology` widget and its associated public types | Use the [Utility Network Validate Network Topology component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-validate-network-topology/) instead. See [migration guidance](https://developers.arcgis.com/javascript/latest/utility-network/editing-utility-networks/#migrate-from-the-legacy-topology-validation-apis). | 5.0 |
| `UtilityNetworkValidateTopologyViewModel` and its associated public types | Use [UtilityNetwork.validateTopology()](https://developers.arcgis.com/javascript/latest/references/core/networks/UtilityNetwork/#validateTopology) for workflows without a component UI. See [programmatic validation](https://developers.arcgis.com/javascript/latest/utility-network/editing-utility-networks/#validate-network-topology-with-the-utilitynetwork-class). | 5.0 |
| `esri/widgets/VideoPlayer` and `VideoPlayerProperties` | Use the [Video Player component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-video-player/) instead. | 4.33 |
| `esri/widgets/VideoPlayer/VideoPlayerViewModel` and `VideoPlayerViewModelProperties` | Use the [Video Player component](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-video-player/) instead. | 5.2 |
| `Attribution`, `AttributionViewModel`, and associated public types (`widgets/Attribution.AttributionProperties`, `AttributionViewModelProperties`, `AttributionViewModelState`, `AttributionViewModelAttributionItem`, and `widgets/types.AttributionItem`) | Attribution is displayed automatically in views. Use [`View.attributionVisible`](https://developers.arcgis.com/javascript/latest/references/core/views/View/#attributionVisible) to control visibility and [`View.attributionItems`](https://developers.arcgis.com/javascript/latest/references/core/views/View/#attributionItems) to access items. Map, Scene, and Link Chart components provide equivalent properties. | 5.0 |
| `Mesh.createBox`, `Mesh.createSphere`, `Mesh.createCylinder`, `Mesh.createPlane`, `Mesh.createFromPolygon`, `Mesh.createFromGLTF`, and `CreateFromPolygonParameters` | Use the corresponding functions in [meshUtils](https://developers.arcgis.com/javascript/latest/references/core/geometry/support/meshUtils/) and update imports and parameter types accordingly. Unlike `Mesh.createFromPolygon()`, `meshUtils.createFromPolygon()` is asynchronous and returns a promise, update callers to await the result. | 5.1 |


## Deprecations

New deprecations for version 6.0 are documented on this page.

See the [FAQ](https://developers.arcgis.com/javascript/latest/faq/#what-does-it-mean-when-an-aspect-of-the-sdk-is-deprecated) for more information about the deprecation process and removal timelines.

### Core API deprecations

#### New in 6.0

New deprecations for 6.0 are TBD.

#### Previously announced deprecations

- The version 6.0 (Q1 2027) release is a major release and will *remove* many deprecated APIs, including widgets and UI aspects of `MapView`, `SceneView`, and `LinkChartView`, such as popup and the view UI (which managed default widgets in the view). **Developers should migrate now:** replace widgets with components, and migrate from `MapView`, `SceneView`, and `LinkChartView` to the recommended [`arcgis-map`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/), [`arcgis-scene`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-scene/), and [`arcgis-link-chart`](https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-link-chart/) components. To prepare for 6.0, review the [migration guide](https://developers.arcgis.com/javascript/latest/migrating-to-components/), updated [programming patterns](https://developers.arcgis.com/javascript/latest/programming-patterns/), [tutorials](https://developers.arcgis.com/javascript/latest/tutorials/), and [samples built with components](https://developers.arcgis.com/javascript/latest/sample-code/?tagged=map-components).
- Importing JS Maps SDK modules using `require()` is deprecated since version 5.0 and may be removed at version 6.0. [`$arcgis.import()`](https://www.esri.com/arcgis-blog/products/js-api-arcgis/developers/future-proof-your-arcgis-javascript-app) is the preferred way to import modules in your HTML applications.
- The `__esri` namespace used in TypeScript is no longer supported and will be removed at 6.0. Use individual ESM imports to directly import types from their respective module files instead. See the [TypeScript import changes](https://developers.arcgis.com/javascript/latest/release-notes/#typescript-import-changes) section of the Release notes for more information.

For all other previously announced core API deprecations, see the [Release notes](https://developers.arcgis.com/javascript/latest/release-notes/#core-api-changes).

### Map components deprecations

#### New in 6.0

New deprecations for 6.0 are TBD.

#### Previously announced deprecations

For previously announced map component deprecations, see the [Release notes](https://developers.arcgis.com/javascript/latest/release-notes/#map-components-changes).

### Charts components deprecations

#### New in 6.0

New deprecations for 6.0 are TBD.

#### Previously announced deprecations

For previously announced charts component deprecations, see the [Release notes](https://developers.arcgis.com/javascript/latest/release-notes/#charts-components-changes).
