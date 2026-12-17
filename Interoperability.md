# SOCBB Interop Igalia Status Updates

## November 30 - December 13 2026 (weeks 49-50)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary

This is a report covering weeks 49-50. Of highlight, the WPT test showing the BaseAudioContext async state transition issue was merged while the ChromeStatus entry and DevTrial instructions are in progress, the Intent to Ship for CSS `color-mix()` with one or more colors was requested, the Intent to Ship for `object-fit` and `object-position` on SVG documents is nearly finished with a ChromeStatus entry created for SVG intrinsic sizing, and the other pending experimental worker and selector features were checked with a plan for each.

### BaseAudioContext should not skip suspended state upon construction
- https://crbug.com/40140417
- Feature Status: Preparing DevTrial
  - Add wpt test that clearly shows the async state transition issue:
    - [ MERGED ] https://crrev.com/c/8951437
    - Waiting for the wpt.fyi update
  - ChromeStatus:
    - [ WIP ] https://chromestatus.com/feature/5121097476472832
  - DevTrial instructions:
    - [ WIP ] https://github.com/Igalia/explainers/pull/123

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107
- Still waiting for the review response.

### Worker/Worklet CSP violations on worker/worklet module tree fetching don't fire securitypolicyviolation event
- https://crbug.com/40612680
- Notify worker/worklet fetch failure after CSP violation event
  - [ REVIEW ] https://crrev.com/c/8700836
  - Got review comment from CSP owner, still waiting for the response from Worker owner.

### Use initiator origin for navigating `javascript:` URL
- wpt: html/browsers/origin/inheritance/javascript-url.html
- Exploring feasible solutions, relevant issue, and potential risk
  - 'using previous origin' vs 'using initiator origin'
  - Check for any connection to the origin agent cluster issue
  - Check potential security risk from referencing origin instead of copying.

### Pending experimental features
- SerializeInvalidSelectorsInForgivingSelectorList
  - https://crbug.com/40277472
  - experimental since 153 without UseCounter
  - No ChromeStatus and Intent yet
  - Plan: Prepare PSA and land
- NoSynchronousThrowForCrossOriginBlockedWorker
  - https://crbug.com/40676421
  - experimental since 156
  - UseCounter: https://chromestatus.com/metrics/feature/timeline/popularity/6025 (0.44%)
  - ChromeStatus: https://chromestatus.com/feature/5174660823121920
  - Plan: Prepare DevTrial
- IgnoreSchemeExemptionForImportScriptsMimeTypeCheck
  - https://crbug.com/582540332
  - experimental since 160
  - UseCounter: https://chromestatus.com/metrics/feature/timeline/popularity/6099
  - No ChromeStatus and Intent yet
  - Plan: Wait for 160 stable release and check UseCounter
- DispatchWorkerCSPViolationEventForModuleGraphFetching
  - https://crbug.com/40612680
  - experimental since 157 without UseCounter
  - Waiting for the CSP violation event dispatching order issue fixed (https://crrev.com/c/8700836)
  - Plan: Prepare PSA after the last fix landed.
 
### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - https://crbug.com/41302806
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - [MERGED] https://crrev.com/c/8605547 : support out-of-process SVG.
  - [REVIEW] https://crrev.com/c/8815308 Distinguish SVG natural size from responsive HTML size
    - Needed multiple rounds with all the reviewers, should be finished soon.
    - https://issues.chromium.org/issues/585446852

### SVG intrinsic sizing in an image context
- [INTENT TO SHIP] SVG intrinsic sizing in an image context
  - Created the Chromestatus entry, will send the Intent to Ship this week.
  - https://chromestatus.com/feature/5142356289519616
  - https://crbug.com/40898537

### namespaces in `attr()`
- [NEXT] Support namespaces in `attr()`
  - Will pick up this work after the two above are done.
  - https://crrev.com/c/7931006

### CSS Colors interop issues
- CSS color-mix() with one or more colors
  - https://issues.chromium.org/issues/407806416
  - Intent-to-ship request
    - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6b174487.5788ee7e.56346.01ea.GAE%40google.com
- Color conversion issues
  - Analysis of a few ongoing and stalled CLs (by Fredrik Söderquist)
    - https://chromium-review.googlesource.com/c/chromium/src/+/8060828
    - https://chromium-review.googlesource.com/c/chromium/src/+/8774529
  - Implementing some additional changes to solve the regressions caused by the CLs mentioned before

## November 16 - Nov 29 2026 (weeks 47-48)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary

This report covers weeks 47-48. Of highlight, the CSS Colors fixes (percentages normalization and parsing any number of colors) and the supporting DevTools change were merged, the SharedWorker connect event data fix and the `importScripts()` MIME type checks were merged, all fixes for the BaseAudioContext suspended state have landed behind an experimental flag with use counter data collected, and the Web IDL `async_sequence<T>` runtime type was merged.

### BaseAudioContext should not skip suspended state upon construction
- https://crbug.com/40140417
- All fixes have landed behind the experimental runtime flag (`AudioContextAsyncStateTransitions`)
  - Use counters:
    - AudioContextAsyncStateTransitions (https://chromestatus.com/metrics/feature/timeline/popularity/5779): 3.50%
      - Recorded for every AudioContext that starts. A denominator for the two state-read counters below.
    - AudioContextAsyncTransitionToRunningStateRead (https://chromestatus.com/metrics/feature/timeline/popularity/5780): 1.05%
      - Read `AudioContext.state` before the async initial state transition to "running" completes. (read right after `AudioContext` creation)
      - About 30% (1.05 / 3.50) of pages using AudioContext can get different state when the flag is enabled.
    - AudioContextAsyncTransitionToSuspendedStateRead (https://chromestatus.com/metrics/feature/timeline/popularity/5781): 0.21%
      - Read `AudioContext.state` before the state transition to "suspended" completes. (read right after the `AudioContext.suspend()` call)
      - 6% (0.21 / 3.50) of pages using AudioContext can get different state when the flag is enabled.
  - Since this is a Web-developer-facing change to existing behavior (https://www.chromium.org/blink/launching-features/#behavior-changes) and the metrics show significant potential impact on existing usages, it would be good to collect developer feedback through a Dev trial before shipping.

### Initialize SharedWorker connect event data attribute to the empty string
- https://crbug.com/583449815
- wpt: workers/constructors/SharedWorker/connect-event.html
- [ Merged ] https://crrev.com/c/8667764

### Check MIME types of `data:`, `blob:` and `filesystem:` URLs in Worker importScripts()
- https://crbug.com/582540332
- [ MERGED ] https://crrev.com/c/8754079

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107
- Got review comments from reviewer, suggesting alternative approach that keeps the current API usage. Prepared a new patchset that meets the requirements mentioned in the comment.

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/
- Notify worker/worklet fetch failure after CSP violation event
  - [ REVIEW ] https://crrev.com/c/8700836
  - Got review comments from worker owner, suggesting a new approach of adding a barrier for explicit ordering. Preparing a new patchset by following the suggestion.

### Use initiator origin for navigating `javascript:` URL
- Triaging/Exploring issues
- wpt: html/browsers/origin/inheritance/javascript-url.html (https://wpt.fyi/results/html/browsers/origin/inheritance/javascript-url.html)
- Investigating relevant spec, wg issues, and chromium implementation.

### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - https://crbug.com/41302806
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - [REVIEW] https://crrev.com/c/8605547 : support out-of-process SVG.
  - [REVIEW] https://crrev.com/c/8815308 Distinguish SVG natural size from responsive HTML size
    - Embedding elements do not distinguish SVG natural size from responsive HTML size.
    - https://issues.chromium.org/issues/585446852

### SVG intrinsic sizing in an image context
- [INTENT TO SHIP] SVG intrinsic sizing in an image context
  - Drafting.
  - https://crbug.com/40898537

### namespaces in `attr()`
- [BACKLOG] Support namespaces in `attr()`
  - No recent updates.
  - https://crrev.com/c/7931006

### Memory issue in CSS Animation Iteration Composite
- [CLOSED] Memory issue in CSS Animation Iteration Composite
  - Already fixed.
  - https://crbug.com/488874620

### CSS Colors interop issues
- https://issues.chromium.org/issues/407806416
- Percentages normalization
  - [ MERGED ] https://crrev.com/c/8773813
- New parsing logic to accept any number of colors
  - [ MERGED ] https://crrev.com/c/8797609
- Changes required in the DevTools
  - [ MERGED ] https://chromium-review.googlesource.com/c/devtools/devtools-frontend/+/8835669
- Working on the intent-to-ship

### ReadableStream::from() implementation
- https://issues.chromium.org/issues/40267032
- Implementation of the async_sequence type
  - https://issues.chromium.org/issues/356891478
  - Add the Web IDL `async_sequence<T>` runtime type
    - [ MERGED ] https://crrev.com/c/8630828
  - Blink code generation logic
    - [ WIP ] https://crrev.com/c/8873116


## November 2 - Nov 15 2026 (weeks 45-46)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary

Hello, this is a report covering weeks 45-46. Of highlight, the BaseAudioContext `suspend()`/`resume()` promise ordering fix was merged, the CSS Background shorthand fix and an accompanying Fetch API fix were merged, most of the CLs for reporting CSP violations of worker/worklet module fetches were merged, and new CLs were opened for the SharedWorker connect event data attribute and MIME type checks in `importScripts()`.

### (bugfix) BaseAudioContext should not skip suspended state upon construction
- https://crbug.com/40140417
- Settle AudioContext suspend() and resume() promises in call order
  - [ MERGED ] https://crrev.com/c/8584016

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- Clean up unused method argument/mojo interface field.
  - [ MERGED ] https://crrev.com/c/8689749
- Remove unused 'directive' field from network::mojom::CSPViolation
  - [ MERGED ] https://crrev.com/c/8690025
- Use info level for report-only CSP violations checked in the frame host
  - [ MERGED ] https://crrev.com/c/8690026
- Report CSP violations of worker/worklet module fetches on the creator
  - [ MERGED ] https://crrev.com/c/8277072
- Add base class for common CSP reporting steps to outside context
  - [ MERGED ] https://crrev.com/c/8703255
- Notify worker/worklet fetch failure after CSP violation event
  - [ REVIEW ] https://crrev.com/c/8700836
  - Addressed review comments from CSP owner and got +1.
  - Waiting for the review from Worker owner.

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107
- Uploaded new patchset that follows the review comments. Still waiting for the review.

### Initialize SharedWorker connect event data attribute to the empty string
- https://crbug.com/583449815
- [ REVIEW ] https://crrev.com/c/8667764

### Check MIME types of `data:`, `blob:` and `filesystem:` URLs in importScripts()
- https://crbug.com/582540332
- [ REVIEW ] https://crrev.com/c/8754079

### Fetch API interop issues
- [ MERGED ] https://crrev.com/c/8705914
- Submitted a PR to the WPT repo with a few additional test cases
  - [ MERGED ] https://github.com/web-platform-tests/wpt/pull/64745

### CSS Background interop issues
- The PR 62502 with the new test cases and the fix in the background-valid.html test has been merged, so after waiting for the Chrome sync, we have merged the CL to fix the issue in Chrome
- [ MERGED ] https://github.com/web-platform-tests/wpt/pull/62502
- [ MERGED ] https://crrev.com/c/8301652

### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - Needs support for cross-origin SVG.
  - https://crbug.com/41302806
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - Recent CLs:
    - [MERGED] https://crrev.com/c/8597046 : a11y issue when `SVGEmbeddedAsReplacedElement` is enabled.
    - [REVIEW] https://crrev.com/c/8605547 : support out-of-process SVG.

### Embedding elements do not distinguish SVG natural size from responsive HTML size
- Issue with responsive iframes, found while working on the Intent above.
- https://issues.chromium.org/issues/585446852
- [REVIEWING] Distinguish SVG natural size from responsive HTML size
  - https://crrev.com/c/8815308

### SVG intrinsic sizing in an image context
- [INTENT TO SHIP] SVG intrinsic sizing in an image context
  - Will start as soon as the other Intent succeeds.
  - https://crbug.com/40898537

### hspace and vspace on `<input>`
- [MERGED] Map hspace and vspace on `<input>` only in the Image Button state
  - https://crrev.com/c/8713178
  - https://crbug.com/581012178

### IDNA normalization of '<' and '>'
- [REVIEWING, +1] Let IDNA normalize '<' and '>' before validation
  - Addressing feedback at https://crrev.com/c/8319268
  - https://crbug.com/40256677

### namespaces in `attr()`
- [BACKLOG] Support namespaces in `attr()`
  - No recent updates.
  - https://crrev.com/c/7931006

### Memory issue in CSS Animation Iteration Composite
- [BACKLOG] Memory issue in CSS Animation Iteration Composite
  - Review potential memory issues.
  - https://crbug.com/488874620

## SOCBB Interop Igalia Status Update October 19 - Nov 1 2026 (weeks 43-44)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

Hello, this is a report covering weeks 43-44. Of highlight, the intent to ship for the CSSBackgroundLayerCountIndependence feature was sent and its CL merged, `progress()` no-clamp and equal endpoints support was merged, two of the `object-fit`/`object-position` SVG CLs were merged, and the WPT changes needed for the Service Worker Cache Storage `Vary` fix and the CSS Background shorthand fix were merged.

### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - The current implementation does not support cross-origin SVG. Reviewers have requested that support before moving forward.
  - https://crbug.com/41302806
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - Split into the following CLs:
    - [MERGED] https://crrev.com/c/8547836 : small corner case with the current implementation.
    - [MERGED] https://crrev.com/c/8585219 : issues when `SVGEmbeddedAsReplacedElement` is enabled.
    - [REVIEW] https://crrev.com/c/8597046 : a11y issue when `SVGEmbeddedAsReplacedElement` is enabled.
    - [REVIEW] https://crrev.com/c/8605547 : support out-of-process SVG.

### SVG intrinsic sizing in an image context
- [INTENT TO SHIP] SVG intrinsic sizing in an image context
  - Merged some time ago as experimental, fixed 80 WPT tests.
  - Owners have requested to enable it by default.
  - https://crbug.com/40898537

### progress() no-clamp and equal endpoints
- [MERGED] Support progress() no-clamp and equal endpoints
  - Updated https://crrev.com/c/8429224 following feedback
  - https://crbug.com/40944203

### IDNA normalization of '<' and '>'
- [REVIEWING, +1] Let IDNA normalize '<' and '>' before validation
  - Addressing feedback at https://crrev.com/c/8319268
  - https://crbug.com/40256677

### Tab and newline in KURL::SetProtocol()
- [REVIEWING] Remove tab and newline in KURL::SetProtocol()
  - https://crrev.com/c/8700860
  - https://crbug.com/40889369

### namespaces in `attr()`
- [BACKLOG] Support namespaces in `attr()`
  - Broke down the change into multiple CLs.
  - https://crrev.com/c/7931006

### Memory issue in CSS Animation Iteration Composite
- [BACKLOG] Memory issue in CSS Animation Iteration Composite
  - Review potential memory issues.
  - https://crbug.com/488874620

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- [ REVIEW ] https://crrev.com/c/8277072 (fix for sharedworker)
  - Got review comments / Addressing them.
    - Uploaded new patchset that follows the new direction.
    - Got additional review comments on the new patchset / preparing the fixes as separate CLs:
      - Omit unknown source code location in inspector CSP issue
        - [ MERGED ] https://crrev.com/c/8657479
      - [WIP] Clean up unused method argument/mojo interface field.
      - [WIP] Fix existing error on log level for report-only violation in the frame host.
      - [WIP] Share the common logic to report violation to outside context.
      - [WIP] Dispatch the violation event for the module fetch before notifying the fetch failure.

### CSP check for inline event handler content attributes runs at invocation, not when the attribute is set
- https://crbug.com/559396684, https://crbug.com/576126165
- (regression from CL 8365264) Skip CSP check on inline handler set in document without window
  - [ MERGED ] https://crrev.com/c/8637073

### BaseAudioContext should not skip suspended state upon construction
- https://crbug.com/40140417
- (bugfix) Settle AudioContext suspend() and resume() promises in call order
  - [ REVIEW ] https://crrev.com/c/8584016
  - Got review comments / Addressing them.

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- Waiting for the review response
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107

### Service Worker Cache Storage interop issues
- Landed the WPT PR#63050 with the changes in the vary.py resource file
  - [ MERGED ] https://github.com/web-platform-tests/wpt/pull/63050
  - This will allow us to remove a flakiness entry in the TestExpectations file for the cache-add.https.any.* tests
- Removing the flakiness entry from the TestExpectations file
  - [ REVIEW ] https://crrev.com/c/8703959

### Streams API from() method
- Implementation of the async_sequence type
  - [ MERGED ] https://crrev.com/c/8549013
  - [ REVIEW ] https://crrev.com/c/8630828

### css-color WPT failures
- Investigating the WPT failures in the css-color folder
- color-mix should allow one or more values
  - [ REVIEW ] https://crrev.com/c/8664798
    - This is a refactoring in preparation for the actual fix

### CSS Background interop issues
- The changes in the WPT has been merged in the PR#62502
  - [ MERGED ] https://github.com/web-platform-tests/wpt/pull/62502
- Waiting now for the WPT sync to land the CL with the Chrome fix
  - [ REVIEW ] https://crrev.com/c/8301652/
- Intent-to-ship of the CSSBackgroundLayerCountIndependence feature
  - https://groups.google.com/a/chromium.org/g/blink-dev/c/8m9e2jKtuhg/m/YWoLXWiLCAAJ
  - [ MERGED ] https://crrev.com/c/8683743

### Fetch API interop issues
- Empty Location on a followed redirect
  - [ MERGED ] https://crrev.com/c/8677580
  - Refactoring in preparation of the actual fix


## October 5 - 18 2026 (weeks 41-42)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary
This is a report covering weeks 41-42. Of highlight, the BaseAudioContext suspended-state CL was merged, several Fetch API body-disturbance fixes and the Service Worker Cache Storage `Vary` fix were merged, new CLs were opened for the `object-fit`/`object-position` SVG work, and the Web IDL `async_sequence<T>` type needed for `ReadableStream.from` is under review.

### (bugfix) BaseAudioContext should not skip suspended state upon construction
- https://crbug.com/40140417
- [ MERGED ] https://crrev.com/c/8010828
- Found some issues on fulfilling/rejecting promises of consecutive pause/resume operations when feature enabled. Prepare CL and activate for review:
  - [ REVIEW ] https://crrev.com/c/8584016

### CSP script-src 'trusted-types-eval' on timers
- https://crbug.com/388437274
- [ MERGED ] (test) Update wpt tests for CSP script-src 'trusted-types-eval'
  - https://crrev.com/c/8529548 (Addressed the review comments)
- [ MERGED ] (test) Add WPT tests for 'trusted-types-eval' with Trusted Types policies
  - https://crrev.com/c/8555857 (Tests for bugs on trusted types check order / activated for review)
- [ ABANDONED ] Apply CSP script-src 'trusted-types-eval' to setTimeout and setInterval
  - https://crrev.com/c/8529549 (Reviewer uploaded new CL after the review / abandoned)
- [ ABANDONED ] Run the trusted types check before 'trusted-types-eval' for eval()
  - https://crrev.com/c/8555877 (Prepared to address the review comment / abandoned after the new CL from reviewer)

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- [ REVIEW ] https://crrev.com/c/8277072 (fix for sharedworker)
  - Addressed review comments.
  - Got review comments about the overall direction - need to consider reporting API as well as dispatching violation event.
  - Asked reviewer's preference on how to handle both issues (should handle event dispatching and reporting in a single CL or can fix reporting separately after land event dispatching fix)
  - Preparing wpt tests to check reporting api for this case.

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- Waiting for the review response
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107

### Fetch API interop issues
- Body-disturbance bookkeeping
  - [ MERGED ] https://crrev.com/c/8440398
  - [ MERGED ] https://crrev.com/c/8451204
- Fix the stale bodyUsed assertion in request-disturbed.any.js
  - [ MERGED ] https://crrev.com/c/8562797
- Avoid body reads to be run in nested microtasks
  - [ MERGED ] https://crrev.com/c/8563698
- Ensure Response.redirect() uses UTF-8 encoding
  - [ REVIEW ] https://crrev.com/c/8558399

#### Service Worker Cache Storage interop issues
- Ignore URL fragments when detecting addAll() duplicates
  - https://issues.chromium.org/issues/570354851
  - [ MERGED ] https://crrev.com/c/8517320
- ServiceWorker Cache API fails to observe correct Vary behavior
  - [ MERGED ] https://crrev.com/c/8530166
  - This fix requires some changes in the WPT repo
    - [ REVIEW ] https://github.com/web-platform-tests/wpt/pull/63050
  - Once the WPT PR#63050 is merged we can get rid of a flakiness entry in the TestExpectations

### ReadableStream.from implementation
- Implement the 'from' function of the ReadableStream interface
  - https://issues.chromium.org/issues/40267032
- This task depends on the implementation of the 'async sequence' type
  - https://issues.chromium.org/issues/356891478
  - Add the Web IDL `async_sequence<T>` type to the IDL front end
    - [ REVIEW ] https://crrev.com/c/8549013

### CSS Background interop issues
- Preparing the intent-to-ship request of the "Background layer count independence" feature
  - https://chromestatus.com/feature/5144333908049920

### Preliminary analysis of test failures in WPT folders
- Preliminary analysis of a bunch of test failures in a few WPT folders
  - css/css-sizing, cookiestore

### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - The current implementation does not support cross-origin SVG. Reviewers have requested that support before moving forward.
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - I have opened four CLs for different aspects of the implementation. Currently coordinating with owners.
    - https://crrev.com/c/8547836 : small corner case with the current implementation.
    - https://crrev.com/c/8597046 : a11y issue when `SVGEmbeddedAsReplacedElement` is enabled.
    - https://crrev.com/c/8585219 : issues when `SVGEmbeddedAsReplacedElement` is enabled.
    - https://crrev.com/c/8605547 : support out-of-process SVG.

### progress() no-clamp and equal endpoints
- [REVIEWING] Support progress() no-clamp and equal endpoints
  - Updated https://crrev.com/c/8429224 following feedback
  - https://crbug.com/40944203

### IDNA normalization of '<' and '>'
- [REVIEWING] Let IDNA normalize '<' and '>' before validation
  - Addressing feedback at https://crrev.com/c/8319268
  - https://crbug.com/40256677

### namespaces in `attr()`
- [BACKLOG] Support namespaces in `attr()`
  - Broke down the change into multiple CLs.
  - https://crrev.com/c/7931006

### Memory issue in CSS Animation Iteration Composite
- [BACKLOG] Memory issue in CSS Animation Iteration Composite
  - Review potential memory issues.
  - https://issues.chromium.org/u/1/issues/488874620

## Sept 21 - October 4 2026 (weeks 39-40)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary
This is a report covering weeks 39-40. Of highlight, the change making worker constructors throw a SecurityError synchronously for cross-origin scripts was merged, allowing logical combination pseudo-classes after `::slotted()` and fixing CDATA and null character handling in SVG and MathML were both merged, and work started on Fetch API and Service Worker Cache Storage interop issues, with a fix for ignoring URL fragments when detecting `addAll()` duplicates already merged.

### Worker constructors throw SecurityError synchronously instead of firing an error event asynchronously for cross-origin scripts
- https://crbug.com/40676421
- [ MERGED ] https://crrev.com/c/8267044

### CSP check for inline event handler content attributes runs at invocation, not when the attribute is set
- https://crbug.com/559396684
- (Test) Fix flaky securitypolicyviolation tests added by https://crrev.com/c/8377681
  - [ MERGED ] https://crrev.com/c/8460902

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- [ MERGED ] https://crrev.com/c/8256819 (fix for dedicatedworker/worklet)
- [ REVIEW ] https://crrev.com/c/8277072 (fix for sharedworker)

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107 (Addressed review comments / Waiting for the next review)

### (bugfix) BaseAudioContext should not skip `suspended` state upon construction
- https://crbug.com/40140417
- [ REVIEW ] https://crrev.com/c/8010828 (addressed review comments / Waiting for the next review)

### CSS Background interop issues
- CSS Background shorthands doesn't manage correctly the "initial" values
  - https://issues.chromium.org/issues/40894424
  - https://issues.chromium.org/issues/40423296
  - https://issues.chromium.org/issues/552689413
  - https://issues.chromium.org/issues/552675460
  - [ REVIEW ] https://crrev.com/c/8301652
  - The reviewer has doubts there is enough agreement on the expected behavior among the 3 engines, so he is reluctant to land it as it is
  - I have submitted a PR for the WPT repo with additional test cases to confirm
    - https://github.com/web-platform-tests/wpt/pull/62502
    - I've got approval from Firefox and Apple to merge the PR, which confirms the right behavior implemented in the CL, so we only need the approval from Chrome

### ReadableStreams.from implementation
- https://issues.chromium.org/issues/40267032
- This task depends on the implementation of the 'async sequence' type
  - https://issues.chromium.org/issues/356891478
  - [ MERGED ] https://crrev.com/c/8427239

### Fetch API interop issues
- Body-disturbance bookkeeping
  - [ REVIEW ] https://crrev.com/c/8451204

### Service Worker Cache Storage interop issues
- Ignore URL fragments when detecting addAll() duplicates
  - https://issues.chromium.org/issues/570354851
  - [ MERGED ] https://crrev.com/c/8517320
- Cache Storage keeps only one Vary variant per URL. Analysis and fix plan
  - https://chromium-review.googlesource.com/c/chromium/src/+/8530166
  - This change has the goal of removing a line in the TestExpectations file that indicates flakiness in the service-workers/cache-storage/cache-add.https.any.* tests
  - It requires some changes in the WPT repo
    - https://github.com/web-platform-tests/wpt/pull/63050

### Test failures related to the `attr` attribute
- Investigating the test failures related to the 'attr' attribute
  - There are 2 different bugs related to the failures
  - Support namespaces in advanced attr() - https://crbug.com/387281256
    - Already being worked on
  - Support attr() argument grammar - https://crbug.com/447562303
    - It seems the feature is being implemented, but behind the CSSArgumentGrammar runtime flag with "test" status; that's why it's not enabled in the wpt.fyi and the test fail

### Logical combination pseudo-classes after `::slotted()`
- [MERGED] Allow logical combination pseudo-classes after ::slotted()
  - https://crrev.com/c/8428639
  - https://crbug.com/563075781

### CDATA and null character handling in SVG and MathML
- [MERGED] Fix CDATA and null character handling in SVG and MathML
  - https://crrev.com/c/8424304
  - https://crbug.com/41412594
  - https://crbug.com/536943787

### Explicit line-break strictness for unknown languages
- [MERGED] Preserve explicit line-break strictness for unknown languages
  - https://crrev.com/c/8429844
  - https://crbug.com/563689650

### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - The current implementation does not support cross-origin SVG. Reviewers have requested that support before moving forward.
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - https://crrev.com/c/8429108

### progress() no-clamp and equal endpoints
- [REVIEWING] Support progress() no-clamp and equal endpoints
  - https://crrev.com/c/8429224
  - https://crbug.com/40944203

### IDNA normalization of '<' and '>'
- [REVIEWING] Let IDNA normalize '<' and '>' before validation
  - https://crrev.com/c/8319268
  - https://crbug.com/40256677

### namespaces in `attr()`
- [BACKLOG] Support namespaces in `attr()`
  - Broke down the change into multiple CLs.
  - https://crrev.com/c/7931006

### Memory issue in CSS Animation Iteration Composite
- [BACKLOG] Memory issue in CSS Animation Iteration Composite
  - Potential memory issues.
  - https://issues.chromium.org/u/1/issues/488874620
  - Fix unresolved color handling in gap and SVG paint animations
    - https://crrev.com/c/8303053
  - Fix iteration accumulation for nested interpolation values
    - https://crrev.com/c/8306193


## Sept 7 - 20 2026 (weeks 37-38)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary
This is a report covering weeks 37-38. Of highlight, both the CSP inline event handler fixes were merged, `stroke-dasharray` non-additive interpolation and smooth `text-decoration-thickness` transitions were both merged, and an Intent to Ship was sent for applying `object-fit`/`object-position` to SVG documents in `<object>` and `<embed>`.
 
### CSP check for inline event handler content attributes runs at invocation, not when the attribute is set
- https://crbug.com/559396684
- (Test) Split a test into multiple tests to fix timeouts/failures caused by EventWatcherChaining.
  - Cleaned-up test expectation record: external/wpt/content-security-policy/securitypolicyviolation/targeting.html
  - [ MERGED ] https://crrev.com/c/8377681
- (Interop) Apply CSP to inline event handler content attributes when set
  - [ MERGED ] https://crrev.com/c/8365264
### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- [ REVIEW ] https://crrev.com/c/8256819 (fix for dedicatedworker/worklet - Addressed review comments / Got +1)
- [ REVIEW ] https://crrev.com/c/8277072 (fix for sharedworker)
### Worker constructors throw SecurityError synchronously instead of firing an error event asynchronously for cross-origin scripts
- https://crbug.com/40676421
- [ REVIEW ] https://crrev.com/c/8267044 (Addressed review comments / Got +1)
### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107 (Addressed review comments / Waiting for the next review)
### (bugfix) BaseAudioContext should not skip `suspended` state upon construction
- https://crbug.com/40140417
- [ REVIEW ] https://crrev.com/c/8010828
### CSS Background interop issues
- CSS Background shorthands doesn't manage correctly the "initial" values
  - https://issues.chromium.org/issues/40894424
  - https://issues.chromium.org/issues/40423296
  - https://issues.chromium.org/issues/552689413
  - https://issues.chromium.org/issues/552675460
  - [ REVIEW ] https://crrev.com/c/8301652
  - The reviewer has doubts there is enough agreement on the expected behavior among the 3 engines, so he is reluctant to land it as it is
    - I have submitted a PR for the WPT repo with additional test cases to confirm
    - https://github.com/web-platform-tests/wpt/pull/62502
- Keep the author's list length in bg computed values
  - https://issues.chromium.org/issues/40855581
  - [ MERGED ] https://crrev.com/c/8357772
### ReadableStreams.from implementation
- https://issues.chromium.org/issues/40267032
- This task depends on the implementation of the 'async sequence' type
  - https://issues.chromium.org/issues/356891478
  - [ WIP ] https://crrev.com/c/8427239
### stroke-dasharray non-additive interpolation
- [MERGED] Treat stroke-dasharray as non-additive
  - https://crrev.com/c/8314391
  - https://crbug.com/507903801
### Smooth text-decoration-thickness transitions
- [MERGED] Support smooth text-decoration-thickness transitions
  - https://crrev.com/c/8335028
  - https://crbug.com/361393675
### object-fit and object-position on SVG documents in `<object>` and `<embed>`
- [INTENT TO SHIP] object-fit and object-position apply to SVG documents in `<object>` and `<embed>`
  - https://chromestatus.com/feature/4886345347629056
  - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/6ab09c5b.60d96795.386b54.0022.GAE%40google.com
  - https://crrev.com/c/8429108
### IDNA normalization of '<' and '>'
- [REVIEWING] Let IDNA normalize '<' and '>' before validation
  - https://crrev.com/c/8319268
  - https://crbug.com/40256677
### Logical combination pseudo-classes after `::slotted()`
- [REVIEWING] Allow logical combination pseudo-classes after ::slotted()
  - https://crrev.com/c/8428639
  - https://crbug.com/563075781
### CDATA and null character handling in SVG and MathML
- [REVIEWING] Fix CDATA and null character handling in SVG and MathML
  - https://crrev.com/c/8424304
  - https://crbug.com/41412594
  - https://crbug.com/536943787
### progress() no-clamp and equal endpoints
- [REVIEWING] Support progress() no-clamp and equal endpoints
  - https://crrev.com/c/8429224
  - https://crbug.com/40944203
### Explicit line-break strictness for unknown languages
- [REVIEWING] Preserve explicit line-break strictness for unknown languages
  - https://crrev.com/c/8429844
  - https://crbug.com/563689650
### namespaces in `attr()`
- [IN PROGRESS] Support namespaces in `attr()`
  - Broke down the change into multiple CLs.
  - https://crrev.com/c/7931006
### Memory issue in CSS Animation Iteration Composite
- [IN PROGRESS] Memory issue in CSS Animation Iteration Composite
  - Potential memory issues.
  - https://issues.chromium.org/u/1/issues/488874620
  - Fix unresolved color handling in gap and SVG paint animations
    - https://crrev.com/c/8303053
  - Fix iteration accumulation for nested interpolation values
    - https://crrev.com/c/8306193

## August 24 - September 6 2026 (Weeks 34-35)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary
This is a report covering weeks 35-36. Of highlight, fixes for `color-mix()`/`palette-mix()` percentages adding up to zero and for pixel-length parsing of body margins were both merged, a fix to provide `columnNumber` when dispatching the securitypolicyviolation event was merged, and the CSS Background shorthand serialization issues continue to be worked on.

### `color-mix()` and `palette-mix()` percentages adding up to zero
- [MERGED] Handle color-mix() and palette-mix() percentages adding up to zero
  - https://crrev.com/c/8337347
  - https://crbug.com/445726759

### Pixel-length parsing for body margins
- [MERGED] Use pixel-length parsing for body margins
  - https://crrev.com/c/8321467
  - https://crbug.com/554920796

### stroke-dasharray non-additive interpolation
- [REVIEWING, +1] Treat stroke-dasharray as non-additive
  - https://crrev.com/c/8314391
  - https://crbug.com/507903801

### IDNA normalization of '<' and '>'
- [REVIEWING] Let IDNA normalize '<' and '>' before validation
  - https://crrev.com/c/8319268
  - https://crbug.com/40256677

### Smooth text-decoration-thickness transitions
- [REVIEWING] Support smooth text-decoration-thickness transitions
  - https://crrev.com/c/8335028
  - https://crbug.com/361393675

### namespaces in `attr()`
- [IN PROGRESS] Support namespaces in `attr()`
  - Broke down the change into multiple CLs.
  - https://chromium-review.googlesource.com/c/chromium/src/+/7931006

### Memory issue in CSS Animation Iteration Composite
- [IN PROGRESS] Memory issue in CSS Animation Iteration Composite
  - A feature I implemented seemed to have introduced a potential memory issue. Even though the specific issue has been solved, there are two related ones that still need fixing.
  - https://issues.chromium.org/u/1/issues/488874620
  - Fix unresolved color handling in gap and SVG paint animations
    - https://crrev.com/c/8303053
  - Fix iteration accumulation for nested interpolation values
    - https://crrev.com/c/8306193

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- wpt: https://wpt.fyi/results/content-security-policy/gen?label=master&label=experimental&aligned&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F
- Finished drafting CLs and activated:
  - [ REVIEW ] https://crrev.com/c/8256819 (fix for dedicatedworker/worklet)
  - [ REVIEW ] https://crrev.com/c/8277072 (fix for sharedworker)

### Provide columnNumber when dispatching securitypolicyviolation event
- https://crbug.com/553141289
- wpt: https://wpt.fyi/results/content-security-policy/securitypolicyviolation/blockeduri-inline.html
- [ MERGED ] https://crrev.com/c/8305033

### Triaging CSP related issues
- Avoid reporting source location when script is not executing.
  - wpt: https://wpt.fyi/results/content-security-policy/reporting-api/report-to-directive-allowed-in-meta.https.sub.html?label=master&label=experimental&aligned&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F
  - Explored the spec and discussion:
    - Spec: https://w3c.github.io/webappsec-csp/#create-violation-for-global
    - Discussion: https://github.com/web-platform-tests/wpt/pull/55889
  - Check implementation and draft PoC: https://crrev.com/c/8346567
- Check CSP eagerly when event handler attribute is set via script
  - wpt: https://wpt.fyi/results/content-security-policy/securitypolicyviolation/targeting.html?label=experimental&label=master&aligned
    - The test fails with timeout without providing detailed failure for sub cases. Better to re-write or split the test.
  - Explored the spec: https://html.spec.whatwg.org/multipage/webappapis.html#event-handler-content-attributes
  - Check implementation and draft PoC: https://crrev.com/c/8365264

### Worker constructors throw SecurityError synchronously instead of firing an error event asynchronously for cross-origin scripts
- https://crbug.com/40676421
- [ REVIEW ] https://crrev.com/c/8267044

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- [ REVIEW ] https://crrev.com/c/8090107

### (bugfix) BaseAudioContext should not skip `suspended` state upon construction
- https://crbug.com/40140417
- [ REVIEW ] https://crrev.com/c/8010828

### CSS Background interop issues
- Incorrect serialization of 'background' shorthand's initial values
  - [REVIEW] https://crrev.com/c/8301652
  - [WIP] https://crrev.com/c/8305832
- The background-* shorthand should be serialized based on the layers count
  - [WIP] https://crrev.com/c/8357772


## Aug 10 - Aug 23 2026 (Weeks 33-34)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary

There was work in many areas related to interop over the last two weeks. Of highlight, the fixes for preserving invalid selectors in `:is()` and `:where()` are all merged behind an experimental feature, work began on a CL to fire an asynchronous error event instead of a synchronous SecurityError for worker constructors with cross-origin scripts, and a `:has()` invalidation performance bug was fixed and merged.

### Preserving invalid selectors in `:is()` and `:where()`
- https://crbug.com/40277472
- Fixes are all merged behind the experimental feature (m153).
- Pinged tab for spec update: https://github.com/w3c/csswg-drafts/issues/8356#issuecomment-5277664908

### Worker constructors throw SecurityError synchronously instead of firing an error event asynchronously for cross-origin scripts
- https://crbug.com/40676421
- Created ChromeStatus feature, sent I2S, finished drafting CL and activated for review:
  - ChromeStatus feature: https://chromestatus.com/feature/5174660823121920
  - I2P: https://groups.google.com/a/chromium.org/g/blink-dev/c/os9r6lFGgj4
  - [ REVIEW ] https://crrev.com/c/8267044

### Worker/Worklet CSP violations on module tree fetching don't fire securitypolicyviolation event
- Failures in wpt/content-security-policy/gen/ - https://crbug.com/40612680
- Explore the issue and draft CLs:
  - [ WIP ] https://crrev.com/c/8256819 (fix for dedicatedworker/worklet)
  - [ WIP ] https://crrev.com/c/8277072 (fix for sharedworker)

### Make `blob` URL opaque when it has non-http/https/file inner scheme
- https://crbug.com/534847486
- Waiting for the review:
  - [ REVIEW ] https://crrev.com/c/8090107

### (bugfix) BaseAudioContext should not skip `suspended` state upon construction
- https://crbug.com/40140417
- Merged a CL / waiting for the review:
  - [ MERGED ] https://crrev.com/c/8001352
  - [ REVIEW ] https://crrev.com/c/8010828

### (bugfix) Avoid unnecessary :has() invalidation for attribute-less element insertion
- https://crbug.com/541852835
- Fixed a bug report related to `:has()` invalidation performance:
  - [ MERGED ] https://crrev.com/c/8238272

### CSS Typed OM interop issues

- Core CSS Typed OM interfaces not exposed in Worker context
  - [ MERGED ] https://crrev.com/c/8085260
  - The CSSWG issue 14229 still needs to be discussed, but the PRs for the spec have been approved by Emilio and the WPT have been synced
    - https://github.com/w3c/csswg-drafts/issues/14229
    - https://github.com/web-platform-tests/wpt/pull/61330/
    - https://github.com/w3c/css-houdini-drafts/pull/1177
    - https://github.com/w3c/csswg-drafts/pull/14245
- Wrap out-of-range values into a CSSMathSum value  
  - https://issues.chromium.org/issues/497855649 
  - [ MERGED ] https://crrev.com/c/8248080
- The StylePropertyMap.set method should accept `<custom-ident>`
  - https://issues.chromium.org/issues/40682424
  - [ MERGED ] https://crrev.com/c/8196029


### namespaces in `attr()`
- IN PROGRESS: Support namespaces in `attr()`
  - Submitted a detailed update to the reviewer, addressing his feedback.
  - Reviewer suggested to break down the change in multiple CL, as several different areas are affected.
  - Currently working on addressing feedback and breaking up the current large CL.
  - https://chromium-review.googlesource.com/c/chromium/src/+/7931006

### Memory issue in CSS Animation Iteration Composite
- IN PROGRESS: Memory issue in CSS Animation Iteration Composite
  - A feature I implemented seems to have introduced a potential memory issue. Investigating.
  - https://issues.chromium.org/u/1/issues/488874620



## Jul 27 - Aug 9 2026 (Weeks 31-32)
* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

This is a report covering weeks 31-32. Of highlight, both CLs for preserving invalid selectors in `:is()` and `:where()` were merged, work began investigating why worker constructors throw a SecurityError instead of firing an error event for cross-origin scripts, and several CSS Typed OM interop issues were merged, including simplifying calc expression serialization and extending Typed OM support to more properties and values.

#### Preserving invalid selectors in `:is()` and `:where()`
- wpt: https://wpt.fyi/results/css/selectors/is-where-error-recovery.html?sha=481e27d6ae&label=master&label=experimental&view=test&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F
- Standard discussion (https://github.com/w3c/csswg-drafts/issues/8356):
  - Shared new wpt cases to the discussion (https://github.com/w3c/csswg-drafts/issues/8356#issuecomment-5125703778)
- CLs (Landed behind an experimental feature):
  - [ MERGED ] https://crrev.com/c/8068106 - Preserve invalid selectors in :is() and :where()
  - [ MERGED ] https://crrev.com/c/8061514 - fixup! Preserve invalid selectors in :is() and :where()
- Remaining tasks:
  - Edit the spec.
  - Enable the flag on stable (w/ Intent to Ship)

#### Worker constructors throw SecurityError instead of firing an error event for cross-origin scripts
- Explore the spec, bug, and implementation.
  - wpt: https://wpt.fyi/results/workers/dedicated-worker-in-data-url-context.window.html?label=master&label=experimental&aligned&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F
  - crbug: https://crbug.com/40676421
  - spec:
    - https://html.spec.whatwg.org/multipage/workers.html#run-a-worker
    - https://fetch.spec.whatwg.org/#fetching

#### Incorrect asterisk (`*`) escaping while parsing URL host
- wpt: https://wpt.fyi/results/url/a-element-origin.html?label=master&label=experimental&aligned&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F
- Seems to have the similar issues with the space escaping in the URL host.
  - There is a pending work that has unaddressed concerns on unrecoverable failures in extensions and persistent storages (crrev.com/c/5753305)

#### Make `blob` URL opaque when it has non-http/https/file inner scheme
- [REVIEW] https://crrev.com/c/8090107

#### CSS Typed OM interop issues
- Expose interfaces to Worker Context
  - [ REVIEW ] https://chromium-review.googlesource.com/c/chromium/src/+/8085260
  - The PR to update the WPT has been merged, but Chrome WPT sync process is stalled
    - https://github.com/web-platform-tests/wpt/pull/61330/
  - Discussing some spec changes in the CSS namespace to extend CSS Factories to Worker contexts.
    - https://github.com/w3c/csswg-drafts/issues/14229
    - Submitted 2 spec PRs to apply the required changes
      - https://github.com/w3c/css-houdini-drafts/pull/1177
      - https://github.com/w3c/csswg-drafts/pull/14245
  - Working on the intent-to-ship request
    - https://groups.google.com/a/chromium.org/d/msgid/blink-dev/0786569a-3c4b-421c-af22-a6bc4a717ccc%40igalia.com
- Simplify calc expressions when serializing CSSMathValue instances
  - [ MERGED ] https://chromium-review.googlesource.com/c/chromium/src/+/8196011
- The StylePropertyMap.set method should accept `<custom-ident>`
  - There is a bug upstream to track this issue https://issues.chromium.org/issues/40682424
  - [ WIP ] https://chromium-review.googlesource.com/c/chromium/src/+/8196029
    - The CL covers animation-name, container-name and page CSS properties, but we won't discard adding more properties to the same CL
- Extending the Typed OM support to other properties and values
  - [ MERGED ] https://chromium-review.googlesource.com/c/chromium/src/+/8209360

#### Missing CSSPageDescriptors class in the CSSPageRule IDL definition
- [ WIP ] https://chromium-review.googlesource.com/c/chromium/src/+/8156365
- I have filed the bug https://issues.chromium.org/issues/541924681 to track this issue
  - It seems there are a few related bugs, filed some time ago; see issue 40689765 and issue 40816292.
- Morten has some doubts about the spec, which he shared in the CSSWG issue
  - https://github.com/w3c/csswg-drafts/issues/10105#issuecomment-2292901456
  - https://github.com/w3c/csswg-drafts/issues/5969
  - Apparently we got an agreement of implementing the Descriptor class including only the attributes that are specified in https://drafts.csswg.org/css-page-3/#page-descriptor-table, but with the idea of clarifying the spec issues as soon as possible.
- Sent an intent-to-prototype request
  - https://groups.google.com/a/chromium.org/g/blink-dev/c/tbnEQDyY3JM/m/Yf16btMVAAAJ

---

## Jul 16, 2026 – Jul 30, 2026 (Weeks 29–30)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Summary
Normalizing IIRFilter coefficients in double precision for WebAudio and painting `::marker` symbols with `-webkit-text-fill-color` for `css-lists` were both merged. Work began on making blob URLs opaque when they have a non-http/https/file inner scheme, and the work for preserving invalid selectors in `:is()` and `:where()` is under review alongside a related CSSWG spec discussion.

### Topics & Tasks

#### Preserving Invalid Selectors in `:is()` and `:where()`
* Update `CSSSelector`, `CSSSelectorList`, and `CSSSelectorParser` so invalid selectors in forgiving selector lists can be serialized instead of dropped.
* **Standard Discussion:** [CSSWG Drafts Issue 8356](https://github.com/w3c/csswg-drafts/issues/8356) ([Comment](https://github.com/w3c/csswg-drafts/issues/8356#issuecomment-5042919620)). Needs spec edit to close issue.
* **CLs:**
  * **[ REVIEW ]** Preserve invalid selectors in `:is()` and `:where()` (Got +1, needs fix-up): [Chromium CL 8068106](https://crrev.com/c/8068106)
  * **[ REVIEW ]** Fix-up: [Chromium CL 8061514](https://crrev.com/c/8061514)

#### Make Blob URL Opaque When Inner Scheme is Non-http/https/file
* Apply blob URL rule from the [URL Specification](https://url.spec.whatwg.org/#origin) using inner origin as origin when inner scheme is `http`, `https`, or `file`.
* **Explainer:** [Blob URL Opaque Origin Explainer](https://github.com/Igalia/explainers/tree/main/blob-url-opaque-origin)
* **Feature & Intent:** [Chrome Status Feature](https://chromestatus.com/feature/5079000453087232) | [Intent to Prototype](https://groups.google.com/a/chromium.org/g/blink-dev/c/mS87yfDEzxU)
* **CLs:**
  * **[ REVIEW ]** [Chromium CL 8090107](https://crrev.com/c/8090107)
* > **Note:** The CL fixes behavior of both `url::Origin` and `blink::SecurityOrigin` behind two separate flags (a base feature in `url/url_features` and an experimental runtime feature in Blink). While states can theoretically diverge until enabled by default, this does not block the CL as it introduces no regressions.

#### URL Host Parsing
* Incorrect asterisk (`*`) escaping while parsing URL host: Identified issue and exploring feasible solutions.
  * **[ WIP ]** [Chromium CL 8116847](https://crrev.com/c/8116847)

#### WebAudio IIRFilter Coefficients
* **[ MERGED ]** WebAudio, Normalize IIRFilter coefficients in double precision: [Chromium CL 8082300](https://chromium-review.googlesource.com/c/chromium/src/+/8082300)

#### `css-lists` Marker Symbols
* **[ MERGED ]** Paint `::marker` symbols with `-webkit-text-fill-color`: [Chromium CL 8083120](https://chromium-review.googlesource.com/c/chromium/src/+/8083120)

#### Namespaces in `attr()`
* **[ IN PROGRESS ]** Support namespaces in `attr()` (Large change, working on reviewer feedback): [Chromium CL 7931006](https://chromium-review.googlesource.com/c/chromium/src/+/7931006)

#### CSS Typed OM Interop Issues
* **[ REVIEW ]** Export `CSSStyleValue` hierarchy to Workers: [Chromium CL 8085260](https://chromium-review.googlesource.com/c/chromium/src/+/8085260)
  * Submitted WPT PR to adapt current window-only tests to `any.js` format: [WPT PR 61330](https://github.com/web-platform-tests/wpt/pull/61330/)
  * Preparing [Intent to Ship](https://chromestatus.com/feature/5114591051907072) as requested by reviewer.
* **[ MERGED ]** Interop failures related to `cssmath-serialization`: [Chromium CL 8085260](https://chromium-review.googlesource.com/c/chromium/src/+/8085260)
* **[ WIP ]** Investigate `calc` expression simplification when serializing `CSSMathValues`.
* **[ MERGED ]** Wrapping out-of-range values into `CSSMathValues` issue: [Chromium CL 8085614](https://chromium-review.googlesource.com/c/chromium/src/+/8085614)
* **[ ANALYSIS ]** Allow custom-ident values in `StylePropertyMap.set` method: Preliminary analysis ([Chrome Bug 40682424](https://issues.chromium.org/issues/40682424)). WebKit has supported this since [Safari Technology Preview 161](https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-161).

#### CSS Background Interop Issues
* **[ MERGED ]** Avoid collapsing `background-size` shorthand values unless both are `auto`: [Chromium CL 8034084](https://chromium-review.googlesource.com/c/chromium/src/+/8034084)

---

## Jul 2, 2026 – Jul 16, 2026 (Weeks 27–28)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1V-dIz78giXXi1VhC6ScbO8Qi716EOHl5XlofQDG6-jM/)

### Summary
There was work in many areas related to interop over the last two weeks. Of highlight, implementing `shadowrootslotassignment` for declarative shadow roots was merged, we began investigating a new regression related to CSS Typed OM, a few MediaSource issues were merged, and the work for preserving invalid selectors in `:is()` and `:where()` is under review.

### Topics & Tasks

#### Declarative Shadow Roots (`shadowrootslotassignment`)
* **[ MERGED ]** Implement `shadowrootslotassignment` for declarative shadow roots
  * [Chromium CL 7893946](https://chromium-review.googlesource.com/c/chromium/src/+/7893946)
  * [Intent to Ship](https://chromestatus.com/feature/5178682139344896)

#### Namespaces in `attr()`
* **[ IN PROGRESS ]** Support namespaces in `attr()`
  * Large change, reviewer had a lot of feedback, working on it.
  * [Chromium CL 7931006](https://chromium-review.googlesource.com/c/chromium/src/+/7931006)

#### Editing / Run Interop Issues
* Continue working on the editing/run interop issues: [WPT Results](https://wpt.fyi/results/editing/run?label=master&max-count=2&aligned&view=test&q=seq%28status%3A%21pass%20status%3A%21pass%20status%3A%21pass%20status%3A%21pass%20status%3Apass%20status%3Apass%20status%3Apass%20status%3Apass%29)
* Completed the analysis, but we don't think it's worth continuing work on these issues. Most of the tests are focused on the `execCommand` spec, which is no longer pursued by any major browser engine.

#### Service Worker Interop Issues
* Continue working on Service Worker interop issues: [WPT Results](https://wpt.fyi/results/service-workers?label=master&label=experimental&aligned&q=chrome%3A%21PASS%20edge%3A%21PASS%20firefox%3APASS%20safari%3APASS%20none%28is%3Atentative%29%20none%28is%3Aoptional%29%20%21path%3A%2Fthird_party%2F%20idl)
* Completed analysis, but not sure the task fits into the project's scope.
* Issues are already tracked in [Chrome Bug 422940475](https://issues.chromium.org/issues/422940475) and [Chrome Bug 40364838](https://issues.chromium.org/issues/40364838) (Microsoft engineers appear to be working on 40364838).

#### CSS Background Interop Issues
* Triage additional interop issues in CSS Background test suite.
* **[ REVIEW ]** Avoid collapsing background-size shorthand values unless both are `auto`: [Chromium CL 8034084](https://chromium-review.googlesource.com/c/chromium/src/+/8034084)

#### CSS Typed OM Regression
* Investigating a new regression in CSS Typed OM related folders:
  * **[ MERGED ]** Wrap out-of-range values into a `CSSMathSum` value: [Chromium CL 8024972](https://chromium-review.googlesource.com/c/chromium/src/+/8024972)
  * **[ MERGED ]** Extending Typed OM support to other properties and values: [Chromium CL 8035200](https://chromium-review.googlesource.com/c/chromium/src/+/8035200)
  * **[ WIP ]** The `CSSPositionValue` CSSOM interface should not be exposed: [Chromium CL 8032682](https://chromium-review.googlesource.com/c/chromium/src/+/8032682) | [Chrome Bug 530292679](https://issues.chromium.org/issues/530292679)
  * Core CSS Typed OM interfaces not exposed in Worker context: Preliminary analysis.

#### MediaSource Interop Issues
* **[ MERGED ]** The `activeCue` attribute should return an empty list if no cue is available: [Chromium CL 8004691](https://chromium-review.googlesource.com/c/chromium/src/+/8004691)
* **[ MERGED ]** Automatic text track selection task is not fired at the right moment: [Chromium CL 8005418](https://chromium-review.googlesource.com/c/chromium/src/+/8005418)
* **[ WIP ]** Autoplay hidden is ignored despite `kHiddenAttr` value: [Chromium CL 8008308](https://chromium-review.googlesource.com/c/chromium/src/+/8008308)
* **[ WIP ]** `HTMLTrackElement` should not allow percent-encoded URLs: [Chromium CL 8008327](https://chromium-review.googlesource.com/c/chromium/src/+/8008327)

#### Preserving Invalid Selectors in `:is()` and `:where()`
* Investigate and prepare fix for preserving invalid selectors in `:is()` and `:where()` (updating `CSSSelector`, `CSSSelectorList`, and `CSSSelectorParser` so invalid selectors in forgiving selector list are serialized instead of dropped).
  * **[ MERGED ]** Remove an unnecessary parameter from `ConsumeComplexSelector()`: [Chromium CL 8062612](https://crrev.com/c/8062612)
  * **[ REVIEW ]** Preserve invalid selectors in `:is()` and `:where()`: [Chromium CL 8068106](https://crrev.com/c/8068106)
  * **[ REVIEW ]** Fix silent column combinator parsing failure: [Chromium CL 8061514](https://crrev.com/c/8061514)

#### Pseudo-element Styles Using Sibling Functions
* **[ MERGED ]** Invalidate pseudo-element styles that use sibling functions: [Chromium CL 8028283](https://chromium-review.googlesource.com/c/chromium/src/+/8028283)

#### WebAudio IIRFilter Coefficients
* **[ REVIEW ]** WebAudio, Normalize IIRFilter coefficients in double precision: [Chromium CL 8082300](https://chromium-review.googlesource.com/c/chromium/src/+/8082300)

#### `css-lists` Marker Symbols
* **[ REVIEW ]** css-lists, Paint `::marker` symbols with `-webkit-text-fill-color`: [Chromium CL 8083120](https://chromium-review.googlesource.com/c/chromium/src/+/8083120)

---

## Jun 18, 2026 – Jul 2, 2026 (Weeks 25–26)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Summary
Continued work across declarative shadow roots, supporting namespaces in `attr()`, MediaSource element interop issues, and began investigating Service Worker and Dedicated/Shared Worker issues.

### Topics & Tasks

* **Declarative Shadow Roots (`shadowrootslotassignment`)**
  * **[ UNDER REVIEW ]** Implement `shadowrootslotassignment` for declarative shadow roots. Code approved, requires Intent to Ship: [Chromium CL 7893946](https://chromium-review.googlesource.com/c/chromium/src/+/7893946) | [Intent to Ship](https://chromestatus.com/feature/5178682139344896)
* **Namespaces in `attr()`**
  * **[ IN PROGRESS ]** Support namespaces in `attr()`: [Chromium CL 7931006](https://chromium-review.googlesource.com/c/chromium/src/+/7931006)
* **MediaSource Element Interop Issues**
  * **[ MERGED ]** Issues in text track ordering due to errors in `activeCue` logic: [Chromium CL 8004691](https://chromium-review.googlesource.com/c/chromium/src/+/8004691)
  * **[ REVIEW ]** Issues in text track selection: [Chromium CL 8005418](https://chromium-review.googlesource.com/c/chromium/src/+/8005418)
  * **[ WIP ]** Autoplay hidden capabilities buggy (fixes `autoplay-hidden.optional.html`): [Chromium CL 8008308](https://chromium-review.googlesource.com/c/chromium/src/+/8008308)
  * **[ WIP ]** `HTMLTrackElement` should not allow percent-encoded URLs: [Chromium CL 8008327](https://chromium-review.googlesource.com/c/chromium/src/+/8008327)
* **Service Worker & Dedicated/Shared Worker Issues**
  * Initial investigation. Microsoft team working on [Chrome Bug 40364838](https://issues.chromium.org/issues/40364838). Work is incomplete and requires WPT refactoring; might be outside current project scope.

---

## Jun 3, 2026 – Jun 18, 2026 (Weeks 23–24)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Summary
Continued work across several areas, with many issues under review now merged.

### Topics & Tasks

* **Editing**
  * Avoid special metadata tags removal when part of editing content: **[ REVIEW ]** [Chromium CL 7793251](https://chromium-review.googlesource.com/c/chromium/src/+/7793251)
  * Failures in `editing/run`: Initial triage on `justify*` commands algorithm and `italic` command offsets.
  * Preserve white-space style when joining blocks in `contenteditable`: **[ WIP ]** [Chromium CL 7588233](https://chromium-review.googlesource.com/c/chromium/src/+/7588233) | [Chrome Bug 40869970](https://issues.chromium.org/40869970)
* **WebCrypto Operations**
  * **[ MERGED ]** Fix bug in normalization steps of WebCrypto operations: [Chromium CL 791650](https://chromium-review.googlesource.com/c/chromium/src/+/791650)
* **Media Source**
  * **[ MERGED ]** Media source interop fix: [Chromium CL 7828889](https://chromium-review.googlesource.com/c/chromium/src/+/7828889)
* **`autocorrect` Attribute**
  * **[ REVIEW ]** [Chromium CL 7075071](https://chromium-review.googlesource.com/c/chromium/src/+/7075071)
  * **[ REVIEW ]** [Chromium CL 7902322](https://chromium-review.googlesource.com/c/chromium/src/+/7902322)
* **Italic vs. Oblique**
  * **[ MERGED ]** Distinguish italic, oblique, and oblique 14deg in computed `font-style`: [Chromium CL 7771471](https://chromium-review.googlesource.com/c/chromium/src/+/7771471)
  * **[ MERGED ]** Carry `font-style` syntax through animations and transitions: [Chromium CL 7885309](https://chromium-review.googlesource.com/c/chromium/src/+/7885309)
* **`:in-range` and `:out-of-range`**
  * **[ MERGED ]** Invalidate `:in-range` / `:out-of-range` when input `readonly` changes: [Chromium CL 7925491](https://chromium-review.googlesource.com/c/chromium/src/+/7925491)
  * **[ MERGED ]** Fix `:in-range` and `:out-of-range` for reversed time ranges: [Chromium CL 7895742](https://chromium-review.googlesource.com/c/chromium/src/+/7895742)
* **Qualified Names**
  * **[ MERGED ]** [DOM] Split qualified names on the first colon: [Chromium CL 78832988](https://chromium-review.googlesource.com/c/chromium/src/+/78832988)
* **`U+000B` (VT)**
  * **[ MERGED ]** Do not treat `U+000B` (VT) as ASCII whitespace in CSP: [Chromium CL 7862660](https://chromium-review.googlesource.com/c/chromium/src/+/7862660)
* **Declarative Shadow Roots**
  * **[ UNDER REVIEW ]** Implement `shadowrootslotassignment`: [Chromium CL 7893946](https://chromium-review.googlesource.com/c/chromium/src/+/7893946)
* **Namespaces in `attr()`**
  * **[ IN PROGRESS ]** Support namespaces in `attr()`: [Chromium CL 7931006](https://chromium-review.googlesource.com/c/chromium/src/+/7931006)

---

## Apr 22, 2026 – Jun 3, 2026 (Weeks 21–22)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Topics & Tasks

* **Editing**
  * **[ MERGED ]** Wrap elements with default `white-space` behavior: [Chromium CL 7705494](https://chromium-review.googlesource.com/c/chromium/src/+/7705494)
  * **[ REVIEW ]** Avoid removing special elements from metadata section: [Chromium CL 7793251](https://chromium-review.googlesource.com/c/chromium/src/+/7793251)
  * **[ WIP ]** Preserve `white-space` style when joining blocks in `contenteditable`: [Chromium CL 7588233](https://chromium-review.googlesource.com/c/chromium/src/+/7588233) | [Chrome Bug 40869970](https://issues.chromium.org/40869970)
* **Media Source**
  * **[ REVIEW ]** Do not pause player when moved to different document: [Chromium CL 7828889](https://chromium-review.googlesource.com/c/chromium/src/+/7828889)
* **`autocorrect` Attribute**
  * **[ REVIEW ]** [Chromium CL 7075071](https://chromium-review.googlesource.com/c/chromium/src/+/7075071) (I2S approved).
* **CSSWG Discussions**
  * Clarify `:lang()` behavior when language range is not well-formed BCP 47 code: [CSSWG Issue 8720](https://github.com/w3c/csswg-drafts/issues/8720)
  * Serialization of `font-style: oblique`: Resolved `oblique 14deg` computes and serializes to `oblique 14deg` ([CSSWG Issue 8291](https://github.com/w3c/csswg-drafts/issues/8291)).
* **Italic vs. Oblique**
  * **[ UNDER REVIEW ]** Distinguish italic, oblique, and oblique 14deg: [Chromium CL 7771471](https://chromium-review.googlesource.com/c/chromium/src/+/7771471)
* **Qualified Names**
  * **[ UNDER REVIEW ]** Split qualified names on first colon: [Chromium CL 7883298](https://chromium-review.googlesource.com/c/chromium/src/+/7883298) | [Chrome Bug 490251709](https://issues.chromium.org/issues/490251709)
* **`U+000B` (VT)**
  * **[ UNDER REVIEW ]** Do not treat `U+000B` (VT) as ASCII whitespace in CSP: [Chromium CL 7862660](https://chromium-review.googlesource.com/c/chromium/src/+/7862660) | [Chrome Bug 479873900](https://issues.chromium.org/issues/479873900)
* **First Contentful Paint (FCP)**
  * **[ WIP ]** Suppress FCP for non-invertible transforms: [Chromium CL 7734583](https://chromium-review.googlesource.com/c/chromium/src/+/7734583)

---

## Apr 7, 2026 – Apr 22, 2026 (Weeks 15–16)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Topics & Tasks

* **Editing**
  * **[ MERGED ]** WebDriver issue fix for WPT infrastructure: [Chromium CL 7642806](https://chromium-review.googlesource.com/c/chromium/src/+/7642806)
  * **[ REVIEW ]** Editing commands losing original `white-space` behavior: [Chromium CL 7705494](https://chromium-review.googlesource.com/c/chromium/src/+/7705494) | [Chrome Bug 500638465](https://issues.chromium.org/issues/500638465) | [WPT Issue 59067](https://github.com/web-platform-tests/wpt/issues/59067)
* **Control Characters**
  * **[ MERGED ]** Render Cc control characters as visible glyphs: [Chromium CL 7656490](https://chromium-review.googlesource.com/c/chromium/src/+/7656490)
* **SVG `animateMotion`**
  * **[ MERGED ]** Respect CSS `d` property on path elements: [Chromium CL 7665902](https://chromium-review.googlesource.com/c/chromium/src/+/7665902)
* **`lang`**
  * **[ MERGED ]** Reject `:lang()` matches for ill-formed lang attributes: [Chromium CL 7761523](https://chromium-review.googlesource.com/c/chromium/src/+/7761523)
* **WPT Upstream Fixes**
  * **[ MERGED ]** Fix tests matching lang tags: [WPT PR 59296](https://github.com/web-platform-tests/wpt/pull/59296)
  * **[ MERGED ]** Correct Korean mappings: [WPT PR 56554](https://github.com/web-platform-tests/wpt/pull/56554)
  * **[ MERGED ]** Correct interpolation accumulation results: [WPT PR 58497](https://github.com/web-platform-tests/wpt/pull/58497)

---

## Mar 25, 2026 – Apr 7, 2026 (Weeks 13–14)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Topics & Tasks

* **Editing**
  * **[ WIP ]** Wrap inserted node in span to preserve `white-space`: [Chromium CL 7705494](https://chromium-review.googlesource.com/c/chromium/src/+/7705494)
  * **[ REVIEW ]** Fix WebDriver focus/testing infra issue: [Chromium CL 7642806](https://chromium-review.googlesource.com/c/chromium/src/+/7642806)
* **Control Characters**
  * **[ WIP ]** Render Cc control characters as visible glyphs: [Chromium CL 7656490](https://chromium-review.googlesource.com/c/chromium/src/+/7656490)
* **SVG `animateMotion`**
  * **[ WIP ]** SVG `animateMotion` respects CSS `d` property: [Chromium CL 7665902](https://chromium-review.googlesource.com/c/chromium/src/+/7665902)
* **CSS Ruby**
  * **[ WIP ]** Investigating display values (`ruby-base`, `ruby-base-container`, `ruby-text-container`): [Chromium CL 7725437](https://chromium-review.googlesource.com/c/chromium/src/+/7725437) | [WPT Results](https://wpt.fyi/results/css/css-ruby)

---

## Mar 11, 2026 – Mar 25, 2026 (Weeks 11–12)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Topics & Tasks

* **HTML5Lib**
  * **[ MERGED ]** Removal of `<command>` HTML element: [Chromium CL 7633305](https://chromium-review.googlesource.com/c/chromium/src/+/7633305)
  * **[ MERGED ]** Missing step in Agency Adoption algorithm: [Chromium CL 7535115](https://chromium-review.googlesource.com/c/chromium/src/+/7535115)
* **Editing**
  * **[ REVIEW ]** WebDriver focus bug: [Chromium CL 7642806](https://chromium-review.googlesource.com/c/chromium/src/+/7642806)
* **Translate Serialization**
  * **[ MERGED ]** Fix translate serialization in `GetTypeForTranslate()`: [Chromium CL 7637894](https://chromium-review.googlesource.com/c/chromium/src/+/7637894)
* **`scroll-margin` and `padding-margin` Inheritance with Zoom**
  * **[ MERGED ]** Correct inheritance with CSS zoom: [Chromium CL 7665362](https://chromium-review.googlesource.com/c/chromium/src/+/7665362)
* **Resource Timing Metrics**
  * **[ MERGED ]** Fix resource timing metrics when Service Worker fetches subresources: [Chromium CL 7665682](https://chromium-review.googlesource.com/c/chromium/src/+/7665682)
* **Control Characters & Font Updates**
  * **[ WIP ]** Render Cc control characters as visible glyphs (Updating NotoSansSymbols2 font): [Chromium CL 7656490](https://chromium-review.googlesource.com/c/chromium/src/+/7656490)
* **SVG `animateMotion`**
  * **[ WIP ]** Respect CSS `d` property: [Chromium CL 7665902](https://chromium-review.googlesource.com/c/chromium/src/+/7665902)
* **CSS Ruby**
  * **[ WIP ]** Investigating missing features in CSS Ruby.

---

## Mar 1, 2026 – Mar 11, 2026 (Weeks 9–10)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1fn72b6g14VbI4G48NXWLf6qHmOM4dcRkF6J41s1nAVo/)

### Topics & Tasks

* **Editing Related Issues**
  * **[ MERGED ]** [Chromium CL 7511015](https://chromium-review.googlesource.com/c/chromium/src/+/7511015)
* **HTML Parsing Issues**
  * **[ REVIEW ]** [Chromium CL 7535115](https://chromium-review.googlesource.com/c/chromium/src/+/7535115)
  * **[ REVIEW ]** Remove `<command>` element: [Chromium CL 7633305](https://chromium-review.googlesource.com/c/chromium/src/+/7633305)
* **ChromeDriver Issue**
  * Filed upstream bug: [Chrome Bug 490318105](https://issues.chromium.org/issues/490318105)
  * Patched WPT infra: [WPT PR 58290](https://github.com/web-platform-tests/wpt/pull/58290)
  * **[ ABANDONED ]** [Chromium CL 7638650](https://chromium-review.googlesource.com/c/chromium/src/+/7638650)
  * **[ REVIEW ]** [Chromium CL 7642806](https://chromium-review.googlesource.com/c/chromium/src/+/7642806)
* **Iteration Accumulation for CSS Transforms**
  * **[ MERGED ]** Add `AccumulateN` for CSS transform operations: [Chromium CL 7614089](https://chromium-review.googlesource.com/c/chromium/src/+/7614089)
  * **[ MERGED ]** Implement iteration composite accumulation for CSS transforms: [Chromium CL 7572602](https://chromium-review.googlesource.com/c/chromium/src/+/7572602)
  * **[ UNDER REVIEW ]** Fix bug in `GetTypeForTranslate()`: [Chromium CL 7637894](https://chromium-review.googlesource.com/c/chromium/src/+/7637894)
* **Control Characters**
  * **[ WIP ]** Render Cc control characters as visible glyphs: [Chromium CL 7637351](https://chromium-review.googlesource.com/c/chromium/src/+/7637351)

---

## Jan 28, 2026 – Feb 11, 2026

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1Yjp3o3T0E9CCqihdY_-lW3RvriYAqTj5NVGgl4zslro/)

### Topics & Tasks

* **`onanimationcancel` Global Handler**
  * **[ WONTFIX ]** Closed non-reproducible regressions: [Chrome Bug 468000581](https://issues.chromium.org/issues/468000581) | [Chrome Bug 477993725](https://issues.chromium.org/issues/477993725)
* **Empty String in `css-animation-name`**
  * **[ MERGED ]** Treat empty string as invalid: [Chromium CL 7067893](https://chromium-review.googlesource.com/c/chromium/src/+/7067893) | [Spec PR 13151](https://github.com/w3c/csswg-drafts/pull/13151) | [WPT PR 56260](https://github.com/web-platform-tests/wpt/pull/56260)
* **Malformed HTML Tags**
  * **[ WIP ]** Bug in adoption algorithm: [Chromium CL 7535115](https://chromium-review.googlesource.com/c/chromium/src/+/7535115)
* **`font-variant-alternates` Precedence**
  * **[ MERGED ]** Fix precedence over `@font-face` descriptor: [Chromium CL 7509466](https://chromium-review.googlesource.com/c/chromium/src/+/7509466)
* **`text-transform: full-size-kana`**
  * **[ MERGED ]** Implement full-size-kana for Japanese text: [Chromium CL 7525629](https://chromium-review.googlesource.com/c/chromium/src/+/7525629)
* **Multi-keyword `text-transform`**
  * **[ WIP ]** Support multi-keyword values: [WPT Test](https://wpt.fyi/results/css/css-text/text-transform/text-transform-multiple-001.html)
* **`iterationComposite` for CSS Animations**
  * Initial implementation in [Chromium CL 7047878](https://chromium-review.googlesource.com/c/chromium/src/+/7047878).

---

## Jan 13, 2026 – Jan 28, 2026 (Weeks 03–04)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1V-dIz78giXXi1VhC6ScbO8Qi716EOHl5XlofQDG6-jM/edit?usp=sharing)

### Executive Summary
Progress was made on closing major interop tasks, stabilizing prior changes, and advancing alignment with web specifications. Completed WebAudio tasks (specifically `AudioContext` async state transitions), resolved CSS Images gradient regressions, fixed animation/ASAN crashes, and improved standards compliance in text emphasis and font feature precedence.

### Topics & Tasks

* **CSS Images Gradient Regression**
  * **[ MERGED ]** Fix regression in gradient computed values: [Chromium CL 7508374](https://chromium-review.googlesource.com/c/chromium/src/+/7508374) | [Chrome Bug 476742109](https://issues.chromium.org/issues/476742109)
* **Editing Interop**
  * **[ WIP ]** Paragraph merging/deletion style handling: [Chromium CL 7511015](https://chromium-review.googlesource.com/c/chromium/src/+/7511015)
* **WebAudio Transitions**
  * **[ MERGED ]** `AudioContext` async state transitions to "running" and "suspended": [Chromium CL 7266845](https://chromium-review.googlesource.com/c/chromium/src/+/7266845) | [Chrome Bug 40140417](https://issues.chromium.org/issues/40140417)
* **Animations / Crash Fixes**
  * **[ MERGED ]** Fix CHECK failure in `InterpolableLength::ScaleAndAdd`: [Chromium CL 7478868](https://chromium-review.googlesource.com/c/chromium/src/+/7478868) | [Chrome Bug 467366440](https://issues.chromium.org/issues/467366440)
  * **[ MERGED ]** Fix Use-After-Free in `OffsetMapping`: [Chromium CL 7483830](https://chromium-review.googlesource.com/c/chromium/src/+/7483830)
* **CSS Text Emphasis**
  * **[ MERGED ]** Auto value of `text-emphasis-position` in Chinese: [Chromium CL 7510164](https://chromium-review.googlesource.com/c/chromium/src/+/7510164)
  * **[ MERGED ]** Fix `text-emphasis-style` default shape to circle: [Chromium CL 7508985](https://chromium-review.googlesource.com/c/chromium/src/+/7508985)

---

## Dec 16, 2025 – Jan 13, 2026 (Weeks 51–02)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/1Yjp3o3T0E9CCqihdY_-lW3RvriYAqTj5NVGgl4zslro/edit?usp=sharing)

### Topics & Tasks

* **`AudioContext` Async Transitions:** Working on rollout strategies and UseCounters for [Chromium CL 7266845](https://chromium-review.googlesource.com/c/chromium/src/+/7266845).
* **Fuzzer Bugs Triaged:**
  * Interpolation CHECK failure: [Chrome Bug 467366440](https://issues.chromium.org/issues/467366440)
  * Full-width CHECK failure: [Chrome Bug 470442749](https://issues.chromium.org/issues/470442749)
  * Full-width NULL read: [Chrome Bug 472414704](https://issues.chromium.org/issues/472414704)
* **Editing Interop Analysis:** Investigating [WPT Test Failures](https://wpt.fyi/results/editing/other/join-different-white-space-style-left-line-and-right-paragraph.html%3Fmethod%3Dselect-boundary%26left-white-space%3Dnowrap%26right-white-space%3Dpre-wrap?label=master&max-count=2&aligned&view=test&q=seq%28status%3A%21pass%20status%3A%21pass%20status%3A%21pass%20status%3A%21pass%20status%3Apass%20status%3Apass%20status%3Apass%20status%3Apass%29).

---

## Dec 4, 2025 – Dec 16, 2025 (Weeks 49–50)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **Selection API:** `getSelection().anchorNode` side-effects fix: [Chromium CL 7083656](https://chromium-review.googlesource.com/c/chromium/src/+/7083656)
* **Web Animations:**
  * **[ MERGED ]** Support `iterationComposite: accumulate`: [Chromium CL 7047878](https://chromium-review.googlesource.com/c/chromium/src/+/7047878)
* **CSS Selectors:**
  * **[ MERGED ]** Extended language ranges in `:lang()`: [Chromium CL 7048363](https://chromium-review.googlesource.com/c/chromium/src/+/7048363)
* **Text Transforms & Color Parsing:**
  * Correct Korean character expectations: [WPT PR 56554](https://github.com/web-platform-tests/wpt/pull/56554)
  * Full-width collapsed space handling: [Chromium CL 7234894](https://chromium-review.googlesource.com/c/chromium/src/+/7234894)
  * Color parsing fixes: [Chromium CL 7261315](https://chromium-review.googlesource.com/c/chromium/src/+/7261315)
* **Media & Animations:**
  * **[ MERGED ]** Expose `onanimationcancel`: [Chromium CL 7172354](https://chromium-review.googlesource.com/c/chromium/src/+/7172354)
  * **[ WIP ]** `MediaElement` move across documents: [Chromium CL 7210785](https://chromium-review.googlesource.com/c/chromium/src/+/7210785)

---

## Nov 21, 2025 – Dec 4, 2025 (Weeks 47–48)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **`css-animation-name`:** Drafted spec change ([CSSWG PR 13151](https://github.com/w3c/csswg-drafts/pull/13151)) and WPT tests ([WPT PR 56260](https://github.com/web-platform-tests/wpt/pull/56260)). **[ WIP ]** [Chromium CL 7067893](https://chromium-review.googlesource.com/c/chromium/src/+/7067893).
* **Dialog Element WPT Failures:** Addressed focus-on-startup issues in tests: [WPT PR 56270](https://github.com/web-platform-tests/wpt/pull/56270), [WPT PR 56288](https://github.com/web-platform-tests/wpt/pull/56288), and [Chromium CL 7205407](https://chromium-review.googlesource.com/c/chromium/src/+/7205407).
* **Canvas 2D Color Parsing:**
  * **[ MERGED ]** Support unresolved `calc()` values in Canvas 2D: [Chromium CL 7182583](https://chromium-review.googlesource.com/c/chromium/src/+/7182583) | [Chrome Bug 459135661](https://issues.chromium.org/issues/459135661)

---

## Nov 7, 2025 – Nov 21, 2025 (Weeks 45–46)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **CSS Animation Interop:** Split animation serialization work into 3 patches:
  * **[ MERGED ]** Allow `<string>` in `css-animation-name`: [Chromium CL 7067893](https://chromium-review.googlesource.com/c/chromium/src/+/7067893)
  * **[ MERGED ]** Omit default values in `animation` shorthand computed style: [Chromium CL 7122294](https://chromium-review.googlesource.com/c/chromium/src/+/7122294)
  * **[ MERGED ]** Allow `<string>` in `@keyframes-name` style rule: [Chromium CL 7128859](https://chromium-review.googlesource.com/c/chromium/src/+/7128859)
* **CSS Backgrounds:**
  * **[ MERGED ]** Enable 2-value syntax for `background-position-x/y` by default: [Chromium CL 7130739](https://chromium-review.googlesource.com/c/chromium/src/+/7130739)

---

## Oct 23, 2025 – Nov 7, 2025

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **Selection API:** Landed fix returning `direction: "none"` for collapsed selections. Caching live range in `SelectionController`: [Chromium CL 7083656](https://crrev.com/c/7083656).
* **Gamepad API:** Shipped `ongamepadconnected` and `ongamepaddisconnected` event handlers.
* **`text-transform: full-width`:** Relanded in two steps:
  * **[ MERGED ]** Implementation: [Chromium CL 6875479](https://chromium-review.googlesource.com/c/chromium/src/+/6875479)
  * **[ MERGED ]** Enable in experimental mode: [Chromium CL 7030343](https://chromium-review.googlesource.com/c/chromium/src/+/7030343)
* **Extended Language Ranges:** Re-landed parser fix with extra validation: [Chromium CL 7048363](https://chromium-review.googlesource.com/c/chromium/src/+/7048363).
* **Web Animations `iterationComposite`:** Intent to Prototype sent ([Chrome Status](https://chromestatus.com/feature/5198590821662720)). Initial patch: [Chromium CL 7047878](https://chromium-review.googlesource.com/c/chromium/src/+/7047878).

---

## Oct 9, 2025 – Oct 23, 2025

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **Selection API Fixes:**
  * **[ MERGED ]** `removeRange()` throw `NotFoundError`: [Chromium CL 7026953](https://chromium-review.googlesource.com/c/chromium/src/+/7026953)
  * **[ MERGED ]** `onselectionchange` support in `HTMLElement`s: [Chromium CL 7031196](https://chromium-review.googlesource.com/c/chromium/src/+/7031196)
  * **[ MERGED ]** Collapsed selection direction handling: [Chromium CL 7055926](https://chromium-review.googlesource.com/c/chromium/src/+/7055926)
* **CSS Gradients:** Computed style and parsing interpolation fixes: [Chromium CL 7021757](https://chromium-review.googlesource.com/c/chromium/src/+/7021757).

---

## Sep 24, 2025 – Oct 9, 2025 (Weeks 39–40)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **Gamepad API:**
  * **[ MERGED ]** Implement `WindowEventHandlers` extensions for gamepad: [Chromium CL 6984681](https://crrev.com/c/6984681) | [Chrome Status](https://chromestatus.com/feature/5109540852989952)
* **SVG Backgrounds:**
  * **[ MERGED ]** Sizing and positioning fixes for SVG documents in backgrounds: [Chromium CL 6915855](https://chromium-review.googlesource.com/c/chromium/src/+/6915855)
* **Background Position Syntax:**
  * **[ MERGED ]** Side-relative syntax implementation: [Chromium CL 6811401](https://chromium-review.googlesource.com/c/chromium/src/+/6811401)
  * **[ MERGED ]** Computed style fixes for background position: [Chromium CL 6804463](https://chromium-review.googlesource.com/c/chromium/src/+/6804463)

---

## Sep 12, 2025 – Sep 24, 2025 (Weeks 37–38)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **Battery Status API:** Drafted Permissions Policy implementation: [Chromium CL 6945228](https://crrev.com/c/6945228) | [Chrome Bug 40100229](https://issues.chromium.org/issues/40100229).
* **White Space Handling:** Collapsing with control characters and ZWJ/ZWNJ: [Chromium CL 6946846](https://chromium-review.googlesource.com/c/chromium/src/+/6946846).
* **CSS Backgrounds & Gradients:**
  * **[ MERGED ]** Apply `CSSGradient` changes to other properties: [Chromium CL 6722514](https://chromium-review.googlesource.com/c/chromium/src/+/6722514)

---

## Aug 27, 2025 – Sep 12, 2025 (Weeks 35–36)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Topics & Tasks

* **SVG in `<object>` / `<embed>`:**
  * **[ MERGED ]** Treat SVG as replaced elements: [Chromium CL 6884274](https://chromium-review.googlesource.com/c/chromium/src/+/6884274)
* **CSS Color Serialization:**
  * **[ MERGED ]** Fix CSS color space serialization: [Chromium CL 6858231](https://chromium-review.googlesource.com/c/chromium/src/+/6858231)
* **CSS Gradients & `calc()`:**
  * **[ MERGED ]** Simplify `calc()` expressions in gradients: [Chromium CL 6714636](https://crrev.com/c/6714636)
  * **[ MERGED ]** Fix angle values in gradients: [Chromium CL 6881685](https://crrev.com/c/6881685)

---

## Jun 20, 2025 – Aug 27, 2025 (Period Summary & Biweeklies)

* **Scope:** Improving standards compliance and resolving interoperability issues across CSS features.

### Executive Summary of Completed Work
* **CSS Gradient Resolution:**
  * **[ MERGED ]** Computed values resolution in gradient functions: [Chromium CL 6676851](https://chromium-review.googlesource.com/c/chromium/src/+/6676851)
  * **[ MERGED ]** Simplified `calc()` single-literal math: [Chromium CL 6714636](https://chromium-review.googlesource.com/c/chromium/src/+/6714636)
* **CSS Selectors Level 4:**
  * **[ MERGED ]** Extended language ranges support in `:lang()`: [Chromium CL 6677873](https://chromium-review.googlesource.com/c/chromium/src/+/6677873)
* **Text Alignment:**
  * **[ MERGED ]** `text-align: match-parent` implementation: [Chromium CL 6721711](https://chromium-review.googlesource.com/c/chromium/src/+/6721711) | [Chrome Status](https://chromestatus.com/feature/5133972077805568)
* **SVG Embedding:**
  * **[ MERGED ]** SVGs inside `<object>`/`<embed>` treated as replaced elements (fixes 62 WPT tests).

---

### Archive: Biweekly Breakdown (June – August 2025)

#### Aug 14 – Aug 27, 2025 (Weeks 33–34)
* **CSS Gradients:** Work expanding resolution logic to other properties ([Chromium CL 6722514](https://chromium-review.googlesource.com/c/chromium/src/+/6722514)) and angle serialization ([Chromium CL 6811401](https://chromium-review.googlesource.com/c/chromium/src/+/6811401)).
* **`text-transform: full-width`:** [Chromium CL 6790585](https://chromium-review.googlesource.com/c/chromium/src/+/6790585) merged, reverted due to Win10 failure ([Chromium CL 6867371](https://chromium-review.googlesource.com/c/chromium/src/+/6867371)), and reland prepared ([Chromium CL 6875479](https://chromium-review.googlesource.com/c/chromium/src/+/6875479)).
* **Color Serialization:** Fix for HSL, HWB, Lab, RGB spaces ([Chromium CL 6858231](https://chromium-review.googlesource.com/c/chromium/src/+/6858231)).

#### Jul 30 – Aug 14, 2025 (Weeks 31–32)
* **[ MERGED ]** Extended language ranges in `:lang()` ([Chromium CL 6677873](https://chromium-review.googlesource.com/c/chromium/src/+/6677873)).
* **[ MERGED ]** `text-align: match-parent` ([Chromium CL 6721711](https://chromium-review.googlesource.com/c/chromium/src/+/6721711)).
* **[ MERGED ]** SVG as replaced elements in `<object>`/`<embed>`.
* **CSS Images Interop:** Fallback to `image-rendering: pixelated` agreed with WPT ([WPT PR 53930](https://github.com/web-platform-tests/wpt/pull/53930) & [Chromium CL 6794665](https://chromium-review.googlesource.com/c/chromium/src/+/6794665)).

#### Jul 17 – Jul 30, 2025
* **Image Rendering & WPT Fuzzy Tags:** Discussions on pixelated fallback and WPT annotation infrastructure ([Chrome Bug 434057608](https://crbug.com/434057608)).
* **CJK Text Transforms:** Initial implementation for `text-transform: full-width` ([Chromium CL 6790585](https://chromium-review.googlesource.com/c/chromium/src/+/6790585)).

#### Jul 2 – Jul 17, 2025 (Weeks 27–28)
* **CSS Backgrounds:** **[ REVIEW ]** Omit default values & resolve `calc()` stop offsets in Gradient CSS Values ([Chromium CL 6676851](https://chromium-review.googlesource.com/c/chromium/src/+/6676851)).
* **Language Selectors:** **[ REVIEW ]** Extended language ranges parser ([Chromium CL 6677873](https://chromium-review.googlesource.com/c/chromium/src/+/6677873)).
* **Text Alignment:** **[ REVIEW ]** `text-align: match-parent` ([Chromium CL 6721711](https://chromium-review.googlesource.com/c/chromium/src/+/6721711)).

#### Jun 20 – Jul 2, 2025
* **[ MERGED ]** Omit default values in Gradient CSS Values serialization: [Chromium CL 6638812](https://chromium-review.googlesource.com/c/chromium/src/+/6638812/).
* **Language Selectors:** Created patch implementing extended language ranges for `:lang()` ([Chromium CL 6677873](https://chromium-review.googlesource.com/c/chromium/src/+/6677873)).

#### Initial Kickoff (Jun 20, 2025)
* **Baseline Content-Alignment:** Prototype created for `align-content: last-baseline` ([Chromium CL 6625778](https://chromium-review.googlesource.com/c/chromium/src/+/6625778)). Raised implementation gaps with CSSWG.
* **Gradient Serialization:** Filed [Chrome Bug 424157326](https://issues.chromium.org/issues/424157326) and submitted initial fix ([Chromium CL 6638812](https://chromium-review.googlesource.com/c/chromium/src/+/6638812/)).
