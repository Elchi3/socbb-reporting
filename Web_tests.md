# SOCBB WPT Tests Igalia Status Updates

**Scope:** Improving the state of web tests in Chromium-based browsers.
**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

## November 30 - December 13 2026 (weeks 49-50)

### Summary

This is a report covering weeks 49-50. Of highlight, two Test Expectations fixes were merged (the tab stop threshold and option accesskey toggling in select with multiple), two more are in review (SVG `preserveAspectRatio` in `<image>` and `half-border-box` in `clip-path`), more `fast/url` tests were migrated to WPT, and five more content_shell.filter entries were cleaned up.

### Test Expectations

#### Tab stop threshold
- [Merged] Use 0.5ch for the tab stop threshold - https://chromium-review.googlesource.com/c/chromium/src/+/8853852
  - https://crbug.com/579016027

#### Option accesskey in select with multiple
- [Merged] Only toggle option by accesskey in select with multiple - https://chromium-review.googlesource.com/c/chromium/src/+/8842287
  - https://crbug.com/579026175

#### SVG images in `<image>`
- [Review] Use the image's preserveAspectRatio for SVG images in `<image>` - https://chromium-review.googlesource.com/c/chromium/src/+/8927122
  - https://crbug.com/582904060

#### clip-path
- [Review] Accept half-border-box in clip-path - https://chromium-review.googlesource.com/c/chromium/src/+/8949056
  - https://crbug.com/590399622

### content_shell.filter cleanup
- [Done] Remove css layout api tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8949051
- [Done] Remove css color tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8954490
- [Done] Remove permissions policy tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8955948
- [Done] Remove network error logging tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8948990
- [Done] Remove payment request and other tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8953388

### Internal tests cleanup (https://crbug.com/485677942)
- Migrating the entire fast/url directory to WPT through multiple CLs.
  - [Merged] Migrate fast/url host, IP address and port tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8866766
  - [Merged] Migrate fast/url fragment, query, mailto and EUC-KR tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8902922
  - [Review] Migrate fast/url relative URL tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8926722

## November 16 - Nov 29 2026 (weeks 47-48)

This report covers weeks 47-48. Of highlight, several fixes were merged (stale untriaged import expectations, a reference file using Ahem, and skipping view transitions when a new element becomes skipped content), more `fast/` internal tests were removed or migrated to WPT, including `fast/domurl`, `fast/dom/TreeWalker`, `fast/forms/output` and parts of `fast/url`, and more content_shell.filter entries were cleaned up.

### Test Expectations

#### Passing WPTs in untriaged import expectations
- [Merged] Remove passing WPTs from untriaged import expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8813802
  - https://crbug.com/40475877

#### filter-cb-abspos-inline-001-ref.html
- [Merged] Use Ahem in filter-cb-abspos-inline-001-ref.html - https://chromium-review.googlesource.com/c/chromium/src/+/8828368
  - https://crbug.com/582898059

#### View transitions and skipped content
- [Merged] Skip view transition when new element becomes skipped content - https://chromium-review.googlesource.com/c/chromium/src/+/8811542
  - https://crbug.com/582899761

#### Tab stop threshold
- [Review] Use 0.5ch for the tab stop threshold - https://chromium-review.googlesource.com/c/chromium/src/+/8853852
  - https://crbug.com/579016027

#### Option accesskey in select with multiple
- [Review] Only toggle option by accesskey in select with multiple - https://chromium-review.googlesource.com/c/chromium/src/+/8842287
  - https://crbug.com/579026175

#### Test expectations cleanup
- [Done] Remove tests with obsolete paths from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8815327

#### content_shell.filter cleanup
- [Reverted] Remove semantics tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8813007 - Will remain reverted
- [Done] Remove FedCM tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8772985
- [Done] Remove rendering tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8818513
- [Done] Remove focus tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8814810
- [Done] Remove The Window Object tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8819367
- [Done] Remove webappapis tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8818871
- [Done] Remove svg tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8846125
- [Done] Remove virtual CSS backgrounds tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8846126
- [Done] Remove shadow dom tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8845902
- [Done] Remove css masking clip path tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8846488

### Internal Tests

#### Internal Tests already covered by WPT (https://crbug.com/485677942)
- [Merged] Migrate remaining fast/domurl tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8809574
- [Merged] Remove remaining fast/dom/TreeWalker tests covered by WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8829199
- [Merged] Migrate fast/forms/output coverage to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8846263
- [Merged] Migrate fast/url path, segment, scheme and IDNA tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8854010
- [WIP] Migrate fast/url host, IP address and port tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8866766


## November 2 - Nov 15 2026 (weeks 45-46)

Hello, this is a report covering weeks 45-46. Of highlight, the fix for the incorrect mix-blend-mode WPT tests and keeping white space after inline boxes in tables were both merged, the `fast/domurl` and `fast/eventsource` internal tests were removed or migrated to WPT, and more TestExpectations and content_shell.filter entries were cleaned up.


### Test Expectations

#### mix-blend-mode WPT tests
- [Merged] Fix incorrect mix-blend-mode WPT tests - https://crrev.com/c/8666338
  - https://crbug.com/40115725
  - Fixed wrong expected colors and added a missing border-style to the tests.

#### White space after inline boxes in tables
- [Merged] Keep white space after inline boxes in tables - https://chromium-review.googlesource.com/c/chromium/src/+/8720009
  - https://crbug.com/40507408, https://crbug.com/40767860
  - Kept the white space after an inline box in a table, since both go into the same anonymous cell. Follow-up requested by the reviewer to put the change behind a runtime flag.
    - [Review] Add runtime flag for keeping white space after inline in tables - https://chromium-review.googlesource.com/c/chromium/src/+/8827767

#### Test expectations cleanup
- [Done] Clean up TestExpectations file - https://chromium-review.googlesource.com/c/chromium/src/+/8692608
- [Done] Remove obsolete generated mixed content autoupgrade img-tag tests - https://chromium-review.googlesource.com/c/chromium/src/+/8734443
- [Done] Update outdated border spacing test for LayoutNG - https://chromium-review.googlesource.com/c/chromium/src/+/8786281

#### content_shell.filter cleanup
- [Done] Remove CSS text tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8694212
- [Done] Remove misc content_shell.filter tests - https://chromium-review.googlesource.com/c/chromium/src/+/8759791
- [Done] Remove misc tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8772724
- [Done] Remove virtual CSS filter effects tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8769985
- [Done] Remove embedded content tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8777692

### Internal Tests

#### Internal Tests already covered by WPT (https://crbug.com/485677942)
- Removed fast/domurl tests already covered by WPT and moved the missing cases into WPT.
  - [Merged] Remove URLSearchParams web tests covered by WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8750859
  - [Merged] Move URLSearchParams constructor tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8790793
  - [Merged] Migrate legacy URL tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8794971
  - [Merged] Migrate remaining fast/domurl tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8809574
- [Merged] Remove redundant fast/serviceworker interface tests - https://chromium-review.googlesource.com/c/chromium/src/+/8750679
- [Merged] Remove and migrate fast/eventsource tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8736201


## October 19 - Nov 1 2026 (weeks 43-44)

### Summary
Hello, this is a report covering weeks 43-44. Of highlight, support for `text-overflow` as an SVG presentation attribute and matching `.class` selectors on elements in unknown XML namespaces were both merged, a failing `before-as-flex-container` test was rewritten, and more content_shell.filter entries were cleaned up.

Sheet: https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI

### Test Expectations

#### text-overflow as an SVG presentation attribute
- [Merged] Support text-overflow as an SVG presentation attribute - https://crrev.com/c/8607649
  - https://crbug.com/40676629, https://crbug.com/550481743
  - Mapped the text-overflow attribute to its CSS property so it applies as a presentation attribute on SVG elements.

#### before-as-flex-container WPT test
- [Merged] Fix before-as-flex-container WPT test - https://crrev.com/c/8619573
  - https://crbug.com/442769076
  - Rewrote the test, which failed in all browsers due to incorrect expectations.

#### .class selectors in unknown XML namespaces
- [Merged] Match .class selectors on elements in unknown XML namespaces - https://crrev.com/c/8577217
  - https://crbug.com/41276987
  - Allowed class selectors to match elements in any XML namespace, and confirmed no perf regression with Pinpoint.

#### mix-blend-mode WPT tests
- [Review] Fix incorrect mix-blend-mode WPT tests - https://crrev.com/c/8666338
  - https://crbug.com/40115725
  - Fixed wrong expected colors and added a missing border-style to the tests.

#### Test expectations cleanup
- [Done] Reland "Freeze changed scrollbars when sizing position-try candidates" - https://chromium-review.googlesource.com/c/chromium/src/+/8670605
- [Done] Clean up document.domain tests after deprecation - https://chromium-review.googlesource.com/c/chromium/src/+/8563721
- [Done] Clean up encoding test in TestExpectations and others - https://chromium-review.googlesource.com/c/chromium/src/+/8575059

#### content_shell.filter cleanup
- [Done] Remove canvas offscreen tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8305193
- [Done] Remove scroll animations tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8633082
- [Done] Remove webcodec tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8633043
- [Done] Remove wai-aria tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8634425
- [Done] Remove mathml tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8634641
- [Done] Remove cross origin opener policy tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8635053
- [Done] Remove editing tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8633661
- [Done] Remove pointerevents from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8280605

## October 5 - 18 2026 (weeks 41-42)

### Summary
This is a report covering weeks 41-42
Of highlight, the SVG `textPath` `side` attribute was enabled by default, fixes for `svgView()` attribute parsing, fieldset content sizing, and image input width/height were all merged, and several more stale TestExpectations and content_shell.filter entries were cleaned up.

Sheet: https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI

### Test Expectations

#### `side` attribute on SVG textPath
- [Merged] [SVG] Enable the textPath side attribute by default - https://crrev.com/c/8474591
  - ChromeStatus: Feature: SVG textPath side attribute - https://chromestatus.com/feature/5422782593761280
  - Spec PR to add 'side' to the WebIDL: https://github.com/w3c/svgwg/pull/1185

#### clip-text table cell WPT ref
- [Merged] Fix horizontal offset in clip-text table cell WPT ref - https://crrev.com/c/8555797
  - https://crbug.com/503018958
  - Added a missing offset to reference file.

#### svgView() attribute parsing
- [Merged] Allow whitespace around svgView() attributes - https://crrev.com/c/8565458
  - https://crbug.com/552539605
  - Fixed svgView parsing failures by allowing whitespace around attributes and semicolons.

#### Fieldset content sizing
- [Merged] Pass block-size to fieldset content in min/max sizing - https://crrev.com/c/8522097
  - https://crbug.com/368131302
  - Fixed a sizing issue in fieldset content where images with percentage were not sized correctly.

#### ImageInputType Width() and Height()
- [Merged] Update layout first in ImageInputType::Width() and Height() - https://crrev.com/c/8583535
  - https://crbug.com/562529675
  - Changed the order to update style and layout first before checking the layout object, just like HTMLImageElement.

#### .class selectors in unknown XML namespaces
- [WIP] Match .class selectors on elements in unknown XML namespaces - https://crrev.com/c/8577217
  - https://crbug.com/41276987
  - The reviewer mentioned past performance issues. Further investigation needed.

#### Test expectations cleanup
- [Merged] Remove obsolete digital-credentials/webdriver test expectations - https://crrev.com/c/8522861 (https://crbug.com/526682330)
- [Merged] Remove CSS text decor tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8574487
- [Merged] Clean up encoding test in TestExpectations and others - https://chromium-review.googlesource.com/c/chromium/src/+/8575059
- [Merged] Remove stale Linux TestExpectations entry for reuse-web-bundle-resource - https://chromium-review.googlesource.com/c/chromium/src/+/8245900

#### content_shell.filter cleanup
- [Merged] Remove misc content_shell.filter tests - https://chromium-review.googlesource.com/c/chromium/src/+/8574781
- [Merged] Remove NodeList tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8542874
- [Merged] Remove shape outside tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8463639
- [Merged] Remove i18n tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8542196



## Sept 21 - October 4 2026 (weeks 39-40)

### Summary
This is a report covering weeks 39-40. Of highlight, fixes for resetting the cached body color and for a background color mismatch in a MathML `::first-letter` test were merged, enabling the SVG `textPath` `side` attribute by default is blocked on a spec update, and a number of stale TestExpectations and content_shell.filter entries were cleaned up.

### Test Expectations

#### Cached body color reset
- [Merged] Reset cached body color when the last body is removed
  - https://crrev.com/c/8474572
  - https://crbug.com/494341468

#### MathML ::first-letter background color mismatch
- [Merged] Fix background color mismatch in MathML ::first-letter test
  - https://crrev.com/c/8429005
  - https://crbug.com/333971751

#### `side` attribute on SVG textPath
- [WIP] [SVG] Enable the textPath side attribute by default
  - https://crrev.com/c/8474591
  - This enabling CL is blocked on that spec update. Filed a PR to add 'side' to the WebIDL: https://github.com/w3c/svgwg/pull/1185

#### Test expectations cleanup
- [Done] Remove semantics tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8367967
- [Done] Move Mac touch-based test to NeverFixTests - https://chromium-review.googlesource.com/c/chromium/src/+/8462499
- [Done] Clean up remaining references to --enable-file-cookies - https://chromium-review.googlesource.com/c/chromium/src/+/8464480
- [Done] Remove stale Linux TestExpectations entries - https://chromium-review.googlesource.com/c/chromium/src/+/8368559

#### content_shell.filter cleanup
- [Done] Remove CSS overflow and overscroll tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8347510
- [Done] Remove CSS selectors tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8465206
- [Done] Remove CSS text decor and transforms tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8467751
- [Done] Remove CSS motion offset path tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8461600
- [Done] Remove CSS writing mode tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8461599
- [Done] Remove cssom-view tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8489654
- [Done] Remove misc CSS tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8469751
- [Done] Remove CSS ruby tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8503258



## Sept 7 - 20 2026 (weeks 37-28)

**Scope:** Improving the state of web tests in Chromium-based browsers.
**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary
This is a report covering weeks 37-38. Of highlight, fixes for the canvas direction getter, `fetchLater()` empty body handling, and picture-in-picture disposition handling in headless_shell were all merged, and a large number of stale test expectations and content_shell.filter entries were cleaned up.
 
Sheet: https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI
 
### Test Expectations
 
#### Canvas direction getter
- [Merged] Reflect the stored keyword in the canvas direction getter
  - https://crrev.com/c/8397490
  - https://crbug.com/385194416
#### Allow empty body in fetchLater()
- [Merged] https://crrev.com/c/8342967
  - https://crbug.com/507904104
#### NEW_PICTURE_IN_PICTURE disposition in headless_shell
- [Merged] Handle NEW_PICTURE_IN_PICTURE disposition in headless_shell
  - https://crrev.com/c/8396086
  - https://crbug.com/457475594
#### text-combine-upright-compression reftests stabilization
- [Merged] Stabilize text-combine-upright-compression reftests
  - https://crrev.com/c/8357089
  - https://crbug.com/40527323
#### object-position-svg reftests fuzzy matching
- [Merged] Add fuzzy match to object-position-svg reftests
  - https://crrev.com/c/8343367
  - https://crbug.com/40747033
#### Create-blocked-port.any.js timeout
- [Merged] Add timeout=long to Create-blocked-port.any.js
  - https://crrev.com/c/8377701
  - https://crbug.com/332467110
#### Stale about:blank reftest expectations
- [Merged] Remove stale about:blank reftest expectations
  - https://crrev.com/c/8378523
  - https://crbug.com/40598320
#### Label rendering for standalone option and optgroup
- [WIP] Fix label rendering for standalone option and optgroup
  - https://crrev.com/c/8417301
  - https://crbug.com/489882869
#### Bluetooth permissions-policy tests
- [WIP] Skip response-consumed check in Bluetooth permissions-policy tests
  - https://crrev.com/c/8366826
  - https://crbug.com/492578951
#### Test expectations cleanup
- [Merged] Remove CSS backgrounds tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8350717
- [Merged] Remove WASM code caching tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8391302
- [Merged] Remove stale rust xml test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8364441
#### content_shell.filter cleanup
- [Merged] Remove css paint and position tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8365426
- [Merged] Remove CSS layout API tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8341100
- [Merged] Remove CSS inline tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8340135
- [Merged] Remove CSS list and masking tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8341477
- [Merged] Remove CSS content test from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8341872 


## August 24 - September 6 2026 (Weeks 35-36)

**Scope:** Improving the state of web tests in Chromium-based browsers.

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary
This is a report covering weeks 35-36. Of highlight, implementing the `side` attribute on SVGTextPathElement, scrolling anchor-positioned fixed boxes into view on focus, and resetting font orientation for canvas 2D fonts were all merged, and a large number of stale test expectations and content_shell.filter entries were cleaned up.

### Test Expectations

#### `side` attribute on SVGTextPathElement
- Implement the `side` attribute on SVGTextPathElement ("left"/"right") (crbug.com/40362379, crbug.com/499073687)
  - [Merged] https://crrev.com/c/8220847
  - Currently at the Prepare to Ship stage: https://chromestatus.com/feature/5422782593761280

#### Scroll anchor-positioned fixed boxes into view on focus
- crbug.com/469481151
  - [Merged] https://crrev.com/c/8311148
    - Reverted once due to flaky failures only in virtual/fragmented-oof-in-cb. Relanded with TestExpectations entries added for this virtual suite.

#### Canvas 2D font orientation
- Reset font orientation when resolving canvas 2D fonts (crbug.com/433324167)
  - [Merged] https://crrev.com/c/8238611

#### Stale idlharness.https.any expectations for webtransport
- Remove stale idlharness.https.any expectations for webtransport (crbug.com/430125723)
  - [Merged] https://crrev.com/c/8301393

#### Allow empty body in fetchLater()
- crbug.com/507904104
  - [Review] https://crrev.com/c/8342967

#### object-position-svg reftests fuzzy matching
- Add fuzzy match to object-position-svg reftests (crbug.com/40747033)
  - [Review] https://crrev.com/c/8343367

#### text-combine-upright-compression reftests stabilization
- Stabilize text-combine-upright-compression reftests (crbug.com/40527323)
  - [WIP] https://crrev.com/c/8357089

#### Test expectations cleanup
- [Merged] Remove redirect expectation from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8281983
- [Merged] Remove view transitions tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8342418

#### content_shell.filter cleanup
- [Merged] Remove css contain tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8310012
- [Merged] Remove CSS flexbox tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8310352
- [Merged] Remove CSS color test from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8301393
- [Merged] Remove CSS display tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8309374
- [Merged] Remove CSS highlight tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8310467

### Internal Tests

#### Internal Tests already covered by WPT (crbug.com/485677942)
- Migrate MSE multiple-attach/sourcebufferlist coverage to WPT
  - [Merged] https://crrev.com/c/8254912
- Migrate XHR reuse-after-completion tests to WPT
  - [Review] https://crrev.com/c/8174325


## Aug 10 - Aug 23, 2026 (Weeks 33-34)

**Scope:** Improving the state of web tests in Chromium-based browsers.
**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing


### Summary
This is a report covering weeks 33-34. Of highlight from the last two weeks, a fix to hide the scrollbar in transform-iframe-scroll-position was merged, work continued on exposing the `side` attribute on SVGTextPathElement and on resetting font orientation for canvas 2D fonts, and a large number of stale test expectations and content_shell.filter entries were cleaned up.

### Test Expectations

#### `side` attribute on SVGTextPathElement
- Expose the `side` attribute on SVGTextPathElement, supporting "left" and "right" values — for side="right", text positions are mapped from the end of the path and the tangent direction is reversed (crbug.com/40362379, crbug.com/499073687)
  - [Review] [SVG] Implement the side attribute for textPath - https://chromium-review.googlesource.com/c/chromium/src/+/8220847
    - Currently going through Blink's Intent to Prototype process (https://chromestatus.com/feature/5422782593761280)

#### Canvas 2D font orientation
- Reset font orientation when resolving canvas 2D fonts — canvas 2D fonts must use horizontal orientation regardless of the canvas element's writing mode (crbug.com/433324167)
  - [Review] Reset font orientation when resolving canvas 2D fonts - https://chromium-review.googlesource.com/c/chromium/src/+/8238611

#### transform-iframe-scroll-position scrollbar
- Hide scrollbar in transform-iframe-scroll-position — the iframe's own scrollbar was showing up and breaking the pixel comparison against the reference, unrelated to the rotate transform (crbug.com/332572643)
  - [Merged] Hide scrollbar in transform-iframe-scroll-position - https://chromium-review.googlesource.com/c/chromium/src/+/8228246

#### Obsolete/stale test expectations cleanup
- [Merged] Remove obsolete test expectations for fenced frame anchor focus - https://chromium-review.googlesource.com/c/chromium/src/+/8235952
- [Done] Remove obsolete selectedcontent-nested test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8262708
- [Done] Remove stale TestExpectation for svg painting test - https://chromium-review.googlesource.com/c/chromium/src/+/8180969
- [Done] Remove stale TestExpectations entries for critical-ch tests on Linux - https://chromium-review.googlesource.com/c/chromium/src/+/8187834
- [Done] Remove stale TestExpectation and orphaned baseline for v8 test - https://chromium-review.googlesource.com/c/chromium/src/+/8251177
- [Done] Remove stale TestExpectations entry for table-border-1.html - https://chromium-review.googlesource.com/c/chromium/src/+/8246400
- [Reverted] Rebaseline hit-test-counts.html and remove stale expectation - https://chromium-review.googlesource.com/c/chromium/src/+/8248121
- [Done] Remove stale TestExpectation for scrolling test - https://chromium-review.googlesource.com/c/chromium/src/+/8249580
- [Done] Remove stale TestExpectations for fetch metadata test - https://chromium-review.googlesource.com/c/chromium/src/+/8249580
- [Done] Remove obsolete performance-measure-null-exception.html test - https://chromium-review.googlesource.com/c/chromium/src/+/8254358
  - This test was checking if passing 'null' to a function threw an error, but that is now an allowed value, so the test is no longer needed
- [Done] Remove stale TestExpectations entry for scrollbar-thumb-snapping - https://chromium-review.googlesource.com/c/chromium/src/+/8254358
- [Done] Remove stale TestExpectations entries for autoplay timeout tests - https://chromium-review.googlesource.com/c/chromium/src/+/8259763
- [Done] Remove stale CSP test from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8264847
- [Done] Remove stale client hints test from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8263084
- [Done] Remove TestExpectations entries for view-transition tests - https://chromium-review.googlesource.com/c/chromium/src/+/8252217
- [Done] Remove stale embedded content TestExpectations entry - https://chromium-review.googlesource.com/c/chromium/src/+/8260959
- [Reverted] Remove TestExpectation and baseline for wheel-event-transactions - https://chromium-review.googlesource.com/c/chromium/src/+/8243709

#### content_shell.filter cleanup
- [Done] Remove background fetch test from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8184836
- [Done] Remove compositing tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8187699
- [Done] Remove css anchor position tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8259126
- [Done] Specify failing css break test in content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8264250
- [Done] Remove CSS backgrounds tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8265745
- [Done] Mark inline formatting context tests NeverFix on all platforms - https://chromium-review.googlesource.com/c/chromium/src/+/8269721
- [Done] Remove CSS2 tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8263451
- [Done] Remove CSS conditional tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8272492

### Internal Tests

#### Internal Tests already covered by WPT (crbug.com/485677942)
- Migrate internal tests to WPT
  - [Merged] Migrate MSE endofstream-invaliderror tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8129277
  - [Review] Migrate MSE multiple-attach/sourcebufferlist coverage to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8254912
  - [Review] Migrate XHR reuse-after-completion tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8174325


## July 27, 2026 - Aug 7, 2026 (Weeks 31-32)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI)

### Summary
This is a report covering weeks 31-32. There was work in many areas related to WPT test expectations over the last two weeks. Of highlight, fixes for captureStream() tracks not restarting after playback ends and for execute_async_script crashing with a null timeout were both merged, fuzzy matching was added to several reftests, and internal XMLHttpRequest and MSE tests continued to be removed or migrated to WPT.

### Test Expectations

#### `side` attribute on SVGTextPathElement
- [WIP] Expose the `side` attribute on SVGTextPathElement, supporting "left" and "right" values - for side="right", text positions are mapped from the end of the path and the tangent direction is reversed (crbug.com/40362379, crbug.com/499073687)
  - [WIP] [SVG] Implement the side attribute for textPath - https://chromium-review.googlesource.com/c/chromium/src/+/8220847

#### captureStream() tracks not restarting after playback ends
- Fix captureStream() tracks not restarting after playback ends - the captured tracks never fired an "ended" event, so now their sources are stopped via DidStopMediaStreamSource() instead of stopTrack(), and the tracks are recreated when playback restarts (crbug.com/484258336)
  - [Merged] Fix captureStream() tracks not restarting after playback ends - https://chromium-review.googlesource.com/c/chromium/src/+/8184757

#### execute_async_script crash when script timeout is null
- Fix execute_async_script crash when script timeout is null - a null timeout maps to base::TimeDelta::Max(), which can't be stored in a base::Value, so the JS timeout argument is now omitted in that case since undefined is treated as no timeout (crbug.com/479872440)
  - [Merged] Fix execute_async_script crash when script timeout is null - https://chromium-review.googlesource.com/c/chromium/src/+/8190774

#### Fix bugs in the test files themselves
- [Merged] Preserve CRLF in meta charset boundary tests - https://chromium-review.googlesource.com/c/chromium/src/+/8198964 (crbug.com/40834455)
  - Git's EOL normalization was stripping intentional CR bytes, shifting the meta charset position relative to the 1024-byte boundary - disabled Git text conversion for these files and restored the CR bytes
- [Merged] Fix clipboard permissions-policy tests timing out - https://chromium-review.googlesource.com/c/chromium/src/+/8185536 (crbug.com/492280259)
  - The tests sent `{enabled: true/false}`, but `test_feature_availability()` filters on `evt.data.type === 'availability-result'`, so `test.done()` was never called - added the missing `type` field
- [Merged] Add long timeout to 3 accname tests - https://chromium-review.googlesource.com/c/chromium/src/+/8129542 (crbug.com/443203688)
  - These tests generate many dynamic test cases and can exceed the default 10s testharness timeout

#### Canvas 2D stroke pruning
- [Merged] Fix canvas 2D stroke pruning of degenerate zero-length path segments - https://chromium-review.googlesource.com/c/chromium/src/+/8057524
  - Code fix in 2d canvas in the renderer that accounts for zero-length segments by pruning them

#### Fragmentation test baseline
- [Merged] Add missing baseline for fragmentation test - https://chromium-review.googlesource.com/c/chromium/src/+/8073953

#### Fuzzy matching for reftests
- [Merged] Add fuzzy match to jpegxl reftest for JXL's rounding difference - https://chromium-review.googlesource.com/c/chromium/src/+/8173443 (crbug.com/507903802)
- [Merged] Add fuzzy match to rotate keyframes animation reftest - https://chromium-review.googlesource.com/c/chromium/src/+/8173664 (crbug.com/499073688)

#### Obsolete test expectations cleanup
- [Merged] Remove obsolete MathML anchor test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8138000
- [Merged] Remove obsolete Application panel sidebar test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8162042
- [Merged] Remove obsolete mixed-content audio/video-tag test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8198005
- [Merged] Remove obsolete vertical-alignment-slr test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8206247
- [Merged] Remove obsolete cross-origin fullscreen test expectations - https://chromium-review.googlesource.com/c/chromium/src/+/8200047
- [Merged] Remove stale TestExpectations for prerender same-origin subframe test - https://chromium-review.googlesource.com/c/chromium/src/+/8170045
- [Merged] Remove stale Linux-only scroll-animations TestExpectations entries - https://chromium-review.googlesource.com/c/chromium/src/+/8169783
- [Merged] Remove stale TestExpectations for http test failures - https://chromium-review.googlesource.com/c/chromium/src/+/8089256
- [Merged] Remove stale Linux canvas-imageSmoothing TestExpectations entry - https://chromium-review.googlesource.com/c/chromium/src/+/8089061
- [Merged] Remove windows scroll animations from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8182328
- [Merged] Remove TestExpectations entries for threaded composited iframe tests - https://chromium-review.googlesource.com/c/chromium/src/+/8181047
- [Merged] Remove stale Mac scroll-animations tests from TestExpectations - https://chromium-review.googlesource.com/c/chromium/src/+/8178986
- [Merged] Remove stale TestExpectations entry for CSS image animation test - https://chromium-review.googlesource.com/c/chromium/src/+/8179287

#### content_shell.filter cleanup
- [Merged] Remove css2 borders tests from content_shell.filter - https://chromium-review.googlesource.com/c/chromium/src/+/8183972

### Internal Tests

#### Internal Tests already covered by WPT (crbug.com/485677942)
- Remove redundant internal tests
  - [Merged] Remove redundant XMLHttpRequest tests from xmlhttprequest/web-apps - https://chromium-review.googlesource.com/c/chromium/src/+/8173803
- Migrate internal tests to WPT
  - [Review] Migrate XHR reuse-after-completion tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8174325
  - [Review] Migrate MSE endofstream-invaliderror tests to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8129277

#### WPT crashtest migrations
- [Merged] Migrate css-syntax atrule-with-escape-character crashtest to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8169945
- [Merged] Migrate CSS2 float-append-child crashtest to WPT - https://chromium-review.googlesource.com/c/chromium/src/+/8187614


## Jul 16, 2026 – Jul 30, 2026 (Weeks 29–30)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI)

### Summary
Enabling `move()` and `rename()` for directory handles in OPFS was merged, a fix for blank canvas output when chaining CSS filters with `url()` SVG filters was merged, and several internal MSE tests were either removed as redundant or migrated over to WPT.

### Topics & Tasks

#### Feature Fixes & Specs
* **Directory Handle `move()` / `rename()` in OPFS:**
  * **[ MERGED ]** FSA: Enable `move()` and `rename()` for directory handles in OPFS (crbug.com/40198034): [Chromium CL 8000010](https://chromium-review.googlesource.com/c/chromium/src/+/8000010)
* **Negative `overflow-clip-margin` Values:**
  * **[ MERGED ]** Allow `overflow-clip-margin` to accept negative length values per spec to shrink clip edge inward (crbug.com/501216032): [Chromium CL 8117433](https://chromium-review.googlesource.com/c/chromium/src/+/8117433)
* **Blank Canvas Output with CSS & `url()` SVG Filters:**
  * **[ MERGED ]** Fix blank canvas output when chaining CSS filters with `url()` SVG filters (crbug.com/533040707): [Chromium CL 8083705](https://chromium-review.googlesource.com/c/chromium/src/+/8083705)
* **Stale `HasBoxDecorationBackground` on Color-Scheme Change:**
  * **[ MERGED ]** Set `HasBoxDecorationBackground` for dynamic color-scheme mismatch in `SetUseColorAdjustBackground()` (crbug.com/494377597): [Chromium CL 8129680](https://chromium-review.googlesource.com/c/chromium/src/+/8129680)

#### Test File Fixes
* **[ MERGED ]** Fix expected ref for nested SVG sizing keyword tests (crbug.com/434975373): [Chromium CL 8084484](https://chromium-review.googlesource.com/c/chromium/src/+/8084484)
* **[ MERGED ]** Add missing `check-scheme` action in WS stash responder (crbug.com/504770562): [Chromium CL 8105315](https://chromium-review.googlesource.com/c/chromium/src/+/8105315)
* **[ MERGED ]** Fix wrong values in suggestion-picker mouse-operations tests (crbug.com/40215845): [Chromium CL 8136179](https://chromium-review.googlesource.com/c/chromium/src/+/8136179)
* **[ REVIEW ]** Add long timeout to 3 accname tests to prevent default 10s timeout (crbug.com/443203688): [Chromium CL 8129542](https://chromium-review.googlesource.com/c/chromium/src/+/8129542)

#### Obsolete Test Expectations Removals
* **[ MERGED ]** Remove obsolete DevTools insertion-order test expectations: [Chromium CL 8069257](https://chromium-review.googlesource.com/c/chromium/src/+/8069257)
* **[ MERGED ]** Remove obsolete CSP inside-worker virtual test expectations: [Chromium CL 8129337](https://chromium-review.googlesource.com/c/chromium/src/+/8129337)

#### Internal Tests Cleanup (crbug.com/485677942)
* **[ MERGED ]** Remove redundant `offset-*` `getComputedStyle` tests from `css3/motion-path`: [Chromium CL 8084382](https://chromium-review.googlesource.com/c/chromium/src/+/8084382)
* **[ MERGED ]** Remove redundant `mediasource-*` tests from `media/media-source`: [Chromium CL 8105856](https://chromium-review.googlesource.com/c/chromium/src/+/8105856)
* **[ MERGED ]** Migrate MSE preload/play-then-seek-back coverage to WPT: [Chromium CL 8123434](https://chromium-review.googlesource.com/c/chromium/src/+/8123434)
* **[ REVIEW ]** Migrate MSE `endofstream-invaliderror` tests to WPT: [Chromium CL 8129277](https://chromium-review.googlesource.com/c/chromium/src/+/8129277)

---

## Jul 2, 2026 – Jul 16, 2026 (Weeks 27–28)

* **Scope:** The main objective is to improve the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

#### TestExpectations & Feature Fixes
* **WebAuthn Failures (crbug.com/508634577):**
  * **[ MERGED ]** Fix wrong status code for invalid webauthn protocol: [Chromium CL 8042178](https://chromium-review.googlesource.com/c/chromium/src/+/8042178)
  * **[ MERGED ]** Remove invalid `signCount=-1` case from webauthn test: [Chromium CL 8043505](https://chromium-review.googlesource.com/c/chromium/src/+/8043505)
  * **[ MERGED ]** Remove obsolete webauthn test expectations: [Chromium CL 8043760](https://chromium-review.googlesource.com/c/chromium/src/+/8043760)
* **`createImageBitmap` Fixes (crbug.com/422811223):**
  * **[ MERGED ]** Fix `createImageBitmap` promise timing: [Chromium CL 8008926](https://chromium-review.googlesource.com/c/chromium/src/+/8008926)
  * **[ MERGED ]** Update `createImageBitmap` baselines for `HTMLVideoElement` pixel values: [Chromium CL 8008966](https://chromium-review.googlesource.com/c/chromium/src/+/8008966)
  * **[ MERGED ]** Fix `createImageBitmap` performance regression (crbug.com/531780534): [Chromium CL 8061406](https://chromium-review.googlesource.com/c/chromium/src/+/8061406)
* **Feature Policy & Cache Controls:**
  * **[ MERGED ]** Expose `PermissionsPolicy` as experimental alias for `FeaturePolicy` (crbug.com/493703182): [Chromium CL 7893748](https://chromium-review.googlesource.com/c/chromium/src/+/7893748)
  * **[ MERGED ]** Parse `Cache-Control: immutable` to override legacy `Pragma: no-cache` (crbug.com/416704402): [Chromium CL 7923907](https://chromium-review.googlesource.com/c/chromium/src/+/7923907)
  * **[ MERGED ]** Pass real `StyleSheetContents` to `@supports selector()` namespace check (crbug.com/40804326): [Chromium CL 8038500](https://chromium-review.googlesource.com/c/chromium/src/+/8038500)
  * **[ REVIEW ]** FSA: Enable `move()` and `rename()` for directory handles in OPFS (crbug.com/40198034): [Chromium CL 8000010](https://chromium-review.googlesource.com/c/chromium/src/+/8000010)
* **Canvas 2D & Baselines:**
  * **[ WIP ]** Fix canvas 2D stroke pruning of degenerate zero-length path segments: [Chromium CL 8057524](https://chromium-review.googlesource.com/c/chromium/src/+/8057524)
  * **[ REVIEW ]** Add missing baselines for service worker update network-id tests: [Chromium CL 8073059](https://chromium-review.googlesource.com/c/chromium/src/+/8073059)
  * **[ WIP ]** [Chromium CL 8073953](https://chromium-review.googlesource.com/c/chromium/src/+/8073953)
* **Obsolete Expectations Removals:**
  * **[ MERGED ]** Remove obsolete `set_client_window_state` expectations: [Chromium CL 8029140](https://chromium-review.googlesource.com/c/chromium/src/+/8029140)
  * **[ REVIEW ]** Remove obsolete DevTools insertion-order expectations: [Chromium CL 8069257](https://chromium-review.googlesource.com/c/chromium/src/+/8069257)

#### Internal Tests Cleanup
* **[ DONE ]** Remove redundant `css3-counter-styles-*` tests from `fast/lists`: [Chromium CL 8042177](https://chromium-review.googlesource.com/c/chromium/src/+/8042177)
* **[ DONE ]** Migrate CSS transitions crashtest to WPT: [Chromium CL 8016794](https://chromium-review.googlesource.com/c/chromium/src/+/8016794)
* **[ DONE ]** Migrate `dom/transforms/css/html` crashtests to WPT: [Chromium CL 8021270](https://chromium-review.googlesource.com/c/chromium/src/+/8021270)
* **[ DONE ]** Migrate `dom/text/normalize-crash-in-spell-checker` to `external/wpt`: [Chromium CL 8035961](https://chromium-review.googlesource.com/c/chromium/src/+/8035961)
* **[ DONE ]** Migrate `css-ruby` crashtests to `external/wpt`: [Chromium CL 8033006](https://chromium-review.googlesource.com/c/chromium/src/+/8033006)
* **[ DONE ]** Migrate misc CSS crashtests to `external/wpt`: [Chromium CL 8036480](https://chromium-review.googlesource.com/c/chromium/src/+/8036480)
* **[ DONE ]** Migrate `css-parser/large-percent-number-crash` to `external/wpt/`: [Chromium CL 8028229](https://chromium-review.googlesource.com/c/chromium/src/+/8028229)
* **[ DONE ]** Migrate `css3/flexbox/anonymous-block-merge-crash` to `wpt/css-flexbox`: [Chromium CL 8028049](https://chromium-review.googlesource.com/c/chromium/src/+/8028049)
* **[ DONE ]** Migrate `css-parser` bracket crashtests to `external/wpt/css-syntax`: [Chromium CL 8031665](https://chromium-review.googlesource.com/c/chromium/src/+/8031665)
* **[ DONE ]** Migrate `css-content` generated-content crashtests to WPT: [Chromium CL 8029795](https://chromium-review.googlesource.com/c/chromium/src/+/8029795)
* **[ DONE ]** Migrate Web Animations crashtests to WPT: [Chromium CL 8036483](https://chromium-review.googlesource.com/c/chromium/src/+/8036483)
* **[ DONE ]** Migrate CSS animations stability crashtests to WPT: [Chromium CL 8027935](https://chromium-review.googlesource.com/c/chromium/src/+/8027935)
* **[ DONE ]** Migrate `css-conditional` crashtest to `external/wpt`: [Chromium CL 8060565](https://chromium-review.googlesource.com/c/chromium/src/+/8060565)
* **[ DONE ]** Migrate `css-backgrounds` crashtests to `external/wpt`: [Chromium CL 8058464](https://chromium-review.googlesource.com/c/chromium/src/+/8058464)
* **[ DONE ]** Migrate `css-contain` `change-text-node-data` crashtests to `external/wpt`: [Chromium CL 8065605](https://chromium-review.googlesource.com/c/chromium/src/+/8065605)
* **[ DONE ]** Migrate misc layout and CSS parser crashtests to `external/wpt`: [Chromium CL 8036482](https://chromium-review.googlesource.com/c/chromium/src/+/8036482)

---

## Jun 18, 2026 – Jul 2, 2026 (Weeks 25–26)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Fix sensor permissions-policy tests timing out
  * **[ DONE ]** Update `createImageBitmap` baselines for `HTMLVideoElement` pixel values
  * **[ DONE ]** Remove obsolete BiDi emulation client hints test expectations
  * **[ DONE ]** Remove stale WebCodecs PCM timeout expectations
  * **[ REVIEW ]** FSA: Enable `move()` and `rename()` for directory handles in OPFS
  * **[ REVIEW ]** Allow `Cache-Control: immutable` to override `Pragma: no-cache`
  * **[ REVIEW ]** Expose `PermissionsPolicy` alias for feature policy
  * **[ WIP ]** Fix `createImageBitmap` promise timing
* **Internal Tests:**
  * **[ DONE ]** Migrate CSS Tables crashtests to WPT
  * **[ DONE ]** Migrate animations crashtests to WPT
  * **[ DONE ]** Migrate CSS transitions crashtests to WPT
  * **[ DONE ]** Migrate Shadow DOM crash test to WPT
* **`content_shell.filter`:**
  * **[ DONE ]** Remove cookie store test from filter
  * **[ DONE ]** Remove console log test from filter
  * **[ DONE ]** Remove cookie attribute tests from filter
  * **[ DONE ]** Add fuzzy tag to CSS filter effect tests
  * **[ DONE ]** Remove compositing mix blend mode tests from filter
  * **[ DONE ]** Remove CSS2 linebox tests from filter
  * **[ DONE ]** Remove CSS pseudo tests from filter
  * **[ DONE ]** Remove Content Security Policy tests from filter
  * **[ DONE ]** Remove CSS fonts tests from filter
  * **[ DONE ]** Remove compat webkit tests from filter

---

## Jun 3, 2026 – Jun 18, 2026 (Weeks 23–24)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Remove obsolete scroll-snap test expectations
  * **[ DONE ]** Remove obsolete Linux CSS pixel test expectations
  * **[ DONE ]** Remove obsolete WebDriver test expectations
  * **[ DONE ]** Fix `requestAll()` handling for multiple permission requests
  * **[ REVIEW ]** Render partial frames from truncated progressive JXL images
  * **[ WIP ]** Expose `PermissionsPolicy` alias for feature policy
  * **[ WIP ]** Remove stale WebCodecs PCM timeout expectations
* **Internal Tests:**
  * **[ DONE ]** Migrate Shadow DOM crashtests to WPT
* **`content_shell.filter`:**
  * **[ WIP ]** Add fuzzy tag to CSS filter effect tests

---

## Apr 22, 2026 – Jun 3, 2026 (Weeks 21–22)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Remove obsolete `window-open-features` test expectations
  * **[ DONE ]** Allow cross-origin-isolated permission in SAB iframe test
  * **[ DONE ]** Remove obsolete selection caret test expectations
  * **[ DONE ]** Run non-integer height popup tests sequentially
  * **[ DONE ]** Remove obsolete flaky CSS test expectations
  * **[ REVIEW ]** Remove obsolete Linux CSS pixel test expectations
  * **[ REVIEW ]** Remove obsolete scroll-snap test expectations
  * **[ WIP ]** Apply `max-width` to table columns
  * **[ WIP ]** Fix `requestAll()` handling for multiple permission requests
  * **[ WIP ]** Fix atomic line breaking tests
* **Internal Tests:**
  * **[ DONE ]** Migrate `fast/mediarecorder/MediaRecorder-audio-video` to WPT
* **`content_shell.filter`:**
  * **[ DONE ]** Remove CSS writing modes `text-combine` tests from filter
  * **[ DONE ]** Remove `backdrop-filter*` tests from filter
  * **[ WIP ]** Add fuzzy tag to account for color offsets

---

## Apr 7, 2026 – Apr 22, 2026 (Weeks 15–16)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Remove obsolete view transition crash test expectations
  * **[ DONE ]** Adjust fuzzy tolerance and add missing baselines for zoom picker tests
  * **[ DONE ]** Fix `querySelector` bug and update baselines for hidpi picker tests
  * **[ DONE ]** Revert "[html] Fix body margin precedence and iframe margin injection" (Landed M147)
  * **[ WIP ]** Pass viewport resolution to SVG filters for `userSpaceOnUse`
  * **[ PENDING ]** Support `closest-corner`/`farthest-corner` in `clip-path` `circle()`/`ellipse()` ([CSSWG Issue 10812](https://github.com/w3c/csswg-drafts/issues/10812))
  * **[ DONE ]** Remove obsolete mixed content plugin, audio/video, and insecure CSS tests
* **Internal Tests:**
  * **[ DONE ]** Remove internal XHR timeout tests covered by WPT
  * **[ WIP ]** Migrate `fast/mediarecorder/MediaRecorder-requestData` to WPT
  * **[ WIP ]** Migrate `fast/mediarecorder/MediaRecorder-audio-video` to WPT
* **`content_shell.filter`:**
  * **[ DONE ]** Remove `float-nowrap-*`, clipboard API, and duplicate accname tests from filter
  * **[ WIP ]** Remove CSS2 backgrounds and duplicate `css-shapes` tests from filter

---

## Mar 25, 2026 – Apr 7, 2026 (Weeks 13–14)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Use `ScopedCSSName` for `animation-name` to fix cross-scope keyframes lookup
  * **[ DONE ]** Allow author stylesheets to use UA `@keyframes` for view transitions
  * **[ DONE ]** Add ancestor validation check for SMIL animations
  * Revert "[html] Fix body margin precedence and iframe margin injection" to align with updated WPT upstream ([WHATWG HTML PR 11881](https://github.com/whatwg/html/pull/11881))
  * **[ DONE ]** Remove obsolete mixed content tests (image, strict mode, CSS)
* **Internal Tests:**
  * **[ DONE ]** Migrate `fast/dom/inert/inert-focus-in-frames` to WPT
  * **[ DONE ]** Remove orphaned `fast/dom/inert` resource
  * **[ DONE ]** Remove redundant tests in `fast/dom/viewport/` and `fast/mediarecorder/`
  * **[ DONE ]** Migrate `fast/mediarecorder/BlobEvent-basic` and `MediaRecorder-requestData` to WPT

---

## Mar 11, 2026 – Mar 25, 2026 (Weeks 11–12)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Use `focus()` in `inert-node-is-uneditable` test
  * **[ DONE ]** Preserve source `effectAllowed` value in drop path
  * **[ DONE ]** Update test expectation on autoscroll web test
  * **[ DONE ]** Update stale expectations for select typeahead tests
  * **[ DONE ]** Clean up `PlzServiceWorker` tests from TestExpectations
  * **[ WIP ]** Use `ScopedCSSName` for `animation-name` to fix cross-scope keyframes lookup
* **Internal Tests:**
  * **[ DONE ]** Remove redundant tests in `fast/dom/inert` [1/n & 2/n]
  * **[ DONE ]** Remove redundant internal test: `indeterminate`
  * **[ WIP ]** Migrate `fast/dom/inert/inert-focus-in-frames` to WPT

---

## Mar 1, 2026 – Mar 11, 2026 (Weeks 9–10)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** [css-color] Map deprecated `ActiveCaption` to `Canvas`
  * **[ DONE ]** [css-color] Make `currentcolor` inherit visited color inside visited links
  * **[ DONE ]** [html] Fix body margin precedence and iframe margin injection
  * **[ DONE ]** [Transforms] Hide scrollbars in `3d-point-mapping-deep` test
  * **[ DONE ]** Update `replaceSelectorCommand-crash` test after Mutation Events removal
  * **[ WIP ]** Preserve source `effectAllowed` value in drop path
* **Internal Tests:**
  * **[ DONE ]** Remove redundant internal tests in `editing/execCommand`
  * **[ DONE ]** Migrate TreeWalker coverage to WPT and remove redundant internal tests

---

## Feb 11, 2026 – Mar 1, 2026 (Weeks 7–8)

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * **[ DONE ]** Handle `content: url()` on `HTMLVideoElement`
  * **[ DONE ]** Update `fixed-under-composited-fixed-scrolled` expectations
  * **[ DONE ]** Remove expectations for missing tests in `lifecycle`, `mathml`, `webvtt`, `webrtc-extensions`, and `web-locks`
  * **[ DONE ]** Remove `MutationEvent` references from DOM/Window web tests & migrate to `MutationObserver`
  * **[ WIP ]** [css-color] Map deprecated `ActiveCaption` to `Canvas`
  * **[ WIP ]** [css-color] Make `currentcolor` inherit visited color inside visited links
  * **[ WIP ]** Avoid enforcing specific `white-space` serialization in join test
* **Internal Tests:**
  * **[ DONE ]** Remove and migrate internal `css3/calc` tests to WPT `css/css-values`
  * **[ DONE ]** Remove redundant test `elementsFromPoint-inline.html` (Added nested inline WPT test)
  * **[ DONE ]** Remove redundant tests in `editing/selection/`

---

## Jan 28, 2026 – Feb 11, 2026

* **Scope:** Improving the state of web tests in Chromium-based browsers.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/)

### Topics & Tasks

* **TestExpectations:**
  * Clean up missing/obsolete test expectations across `webrtc/legacy`, `clear-site-data`, `idlharness`, `css-content`, `css`, `html`, `custom-elements`, and `svg`.
  * Clean up RAB WPT expectations now passing with feature enabled.
  * Remove `MutationEvent` coverage from legacy event init tests and update `constructor.js`.
* **`content_shell.filter`:**
  * Remove `select-as-listbox-default-styles` from filter (Stopped comparing `font-family` in UA style test).
  * Remove stale `external/wpt/html` and other stale filter entries.
* **Internal Tests:**
  * Remove redundant tests across `fast/dom/elementsFromPoint/`, `fast/canvas/`, `pointerevent`, `scroll-restoration`, `domstringlist`, and `border-image-slice`.

---

## Jan 13, 2026 – Jan 28, 2026

* **Scope:** Reduce failing/flaky/crashing tests in `TestExpectations` (~7,400 target) and migrate/clean internal Blink tests (~32,919 target).
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1rceYcaQiR7n6VOF59emYP1KlnGHZ3QizDlxnH-zaKYI/edit?gid=1808011796#gid=1808011796)

### Topics & Tasks

* **TestExpectations:**
  * Remove expectations for missing tests in `webrtc/legacy`, `geolocation-API`, and `clear-site-data`.
* **`content_shell.filter`:**
  * Stop comparing `font-family` in select listbox UA style test.
* **Internal Tests:**
  * Remove redundant tests across `fast/canvas/`, `script-src-wildcards`, `fast/shapes/shape-outside-floats/`, `user-select-none`, `ImageData-fidelity`, and `pointerevent`.

---

## Dec 16, 2025 – Jan 13, 2026

* **Scope:** Initial setup phase for Web_test improvement project. Focusing on analyzing `TestExpectations` and internal Blink tests.

### Topics & Tasks

* **TestExpectations:**
  * **[ MERGED ]** Remove stale Linux expectation for shadow-dom focus WPT
  * **[ MERGED ]** Remove stale Linux expectation for open-features WPT
  * **[ MERGED ]** Remove stale Linux expectation for unsupported-labels WPT
  * **[ MERGED ]** Remove stale Linux expectation for spin-by-blocking-style-sheet
  * **[ WIP ]** Remove stale Linux expectation for pointerlock WPT & MathML WPT
* **`content_shell.filter`:**
  * **[ MERGED ]** Stop comparing `font-family` in select listbox UA style test: [WPT PR 57098](https://github.com/web-platform-tests/wpt/pull/57098)
