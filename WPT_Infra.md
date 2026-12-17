# SOCBB WPT Infra Igalia Status Updates

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

## November 30 - December 13 2026 (weeks 49-50)

### Summary

This is a report covering weeks 49-50. Of highlight, the HTML-AAM date input ATK mappings and the matching aamtests update were merged, the `browsingContext.navigate` navigation ID and wdspec work was merged, the Payment Request automation prototype runs 30 of the 35 manual tests with an explainer published and a positive first response on the spec proposal, the spelling and grammar proposal was discussed at the December 9th WebDriver meeting, and a proof of concept now automates the page zoom viewport check.

### WPT: Cannot test browser-initiated reload
- https://issues.chromium.org/issues/568079742
- [Merged] Allow callers of navigate to get the navigation ID - https://github.com/whatwg/html/pull/13078
- [Merged] [wdspec] Test that browsingContext.navigate doesn't fire a navigate event - https://github.com/web-platform-tests/wpt/pull/63659

### WPT: Prevent duplication between HTML-AAM and Core-AAM tests
- [Fixed] https://issues.chromium.org/issues/574059443
- [Merged] HTML-AAM: update ATK mappings for date, datetime-local, month and week inputs - https://github.com/w3c/aria/pull/2991
- [Merged] aamtests: Update HTML-AAM date input tests for the new ATK mappings - https://github.com/web-platform-tests/wpt/pull/66251

### WPT: Add ability to test with popup blocker enabled
- https://issues.chromium.org/issues/576696063
- Built a Chromium prototype of the command with passing tests
- Currently drafting the explainer

### WPT: Payment Request API requires mock payments to automate tests
- https://issues.chromium.org/issues/576696062
- Built a Chromium prototype, 30 of the 35 manual tests run in automation with it (uploading soon)
- Published an explainer - https://github.com/Igalia/explainers/blob/main/payment-request-automation/README.md
- Proposed an Automation section for the spec - https://github.com/w3c/payment-request/issues/799#issuecomment-7394237650, positive first response from Stephen McGruer

### WPT: Web initiated downloads not possible to test for
- https://issues.chromium.org/issues/570039623
- [In Review, One Approval] [testdriver] Add test_driver.bidi.browsing_context download events - https://github.com/web-platform-tests/wpt/pull/63999 (updated after review)

### WPT: Spelling and Grammar error tests need WPT infra support
- https://issues.chromium.org/issues/40288147
- Discussed at the December 9th WebDriver meeting - https://github.com/w3c/webdriver-bidi/issues/1162#issuecomment-7559790759
- [In Review] Add browsingContext.addTextMarker and browsingContext.removeTextMarker commands - https://github.com/w3c/webdriver-bidi/pull/1232

### Implement a WebDriver endpoint to retrieve an accessibility property bag for automated testing
- https://issues.chromium.org/issues/486968069
- [In Review] Get Accessibility Properties - https://github.com/w3c/webdriver/pull/1960
- Reviewed Add axNodeId and frameId parameters to Accessibility.getPartialAXTree (https://chromium-review.googlesource.com/c/chromium/src/+/8283221) from an outside contributor

### Support native find-in-page in WPT
- https://issues.chromium.org/issues/492228028
- No progress
  - https://github.com/w3c/webdriver-bidi/issues/1157 has no updates, waiting for feedback
  - https://crrev.com/c/8700338 is WIP where improvements proposed to the WebDriver BiDi were prototyped, it cannot be sent for review until there is positive feedback for the approach

### Installable web apps in WPT
- https://issues.chromium.org/issues/494012779
- Made one step
  - https://github.com/w3c/webdriver-bidi/issues/1228 is the formal proposal of extensions to WebDriver BiDi that would shape the new API for managing persistent sessions and install web apps

### Make it possible to test classic scrollbars
- https://issues.chromium.org/issues/570412107
- Made one more step
  - https://crrev.com/c/8910853 is on review

### Timeouts in aamtests
- https://issues.chromium.org/issues/565453068
- No progress but the task is now on other people

### Automate Notifications API
- https://issues.chromium.org/issues/576760752
- No progress
  - https://crrev.com/c/8775914 is still on review

### Automate clicks in tests
- https://issues.chromium.org/issues/570354842
- No progress
  - https://github.com/web-platform-tests/wpt/pull/64033 is still on review

### Trigger loss of 2D canvas context
- https://issues.chromium.org/issues/581318167
- Started the work
  - https://github.com/whatwg/html/issues/13415: sent a proposal for new WebDriver BiDi

### WPT reftests for HDR and wide gamut color
- WPT-side RFC and standardization: no progress
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Still waiting further feedback.

### Mock devices for getUserMedia() tests
- [In Review] Wait for the service to confirm mock camera removal - https://chromium-review.googlesource.com/c/chromium/src/+/8921872
- [WIP] [DevTools] Add Browser.removeMockCamera - https://chromium-review.googlesource.com/c/chromium/src/+/8963269

### Page zoom / device pixel ratio testing
- [In Review] Test image source selection and dimensions at DPR 1.25 and 2 - https://github.com/web-platform-tests/wpt/pull/66237
- [POC] [Blink] Test layout viewport width when page zoom changes - https://chromium-review.googlesource.com/c/chromium/src/+/8979905
  - Automated the page zoom check from the manual WPT `viewport-dimensions-scrollbars-manual.html` using Blink's `testRunner.setPageZoomFactor()`.
  - The test verifies that `window.innerWidth` halves at 200% zoom and returns to its original value at 100% zoom, while `window.outerWidth` stays the same.


## November 16 - Nov 29 2026 (weeks 47-48)

### Summary

This report covers weeks 47-48. Of highlight, the WPT PR exposing `set_viewport()` for page zoom and device pixel ratio testing was merged, the WPT RFC for HDR and wide gamut color reftests was approved, `test_driver.refresh` and the HTML-AAM AT-SPI element tests were merged, and the classic scrollbars Chromium CL and the Notifications API automation CL landed.

#### WPT: Cannot test browser-initiated reload
- https://issues.chromium.org/issues/568079742
- [Merged] [testdriver] Add test_driver.refresh - https://github.com/web-platform-tests/wpt/pull/63627
- [Approved] Navigate with "browser UI" user involvement - #1180 - https://github.com/w3c/webdriver-bidi/pull/1180 (updated, re-approved)
- [Approved] Allow callers of navigate to get the navigation ID - https://github.com/whatwg/html/pull/13078
- [In Review] [wdspec] Test that browsingContext.navigate doesn't fire a navigate event - https://github.com/web-platform-tests/wpt/pull/63659

#### WPT: Prevent duplication between HTML-AAM and Core-AAM tests
- [Fixed] https://issues.chromium.org/issues/574059443
- [Merged] aamtests: Add HTML-AAM AT-SPI element tests - https://github.com/web-platform-tests/wpt/pull/65050
- Follow-up for spec issues revealed by above
  - [In Review] HTML-AAM: map date and datetime-local inputs to ATK_ROLE_DATE_EDITOR - https://github.com/w3c/aria/pull/2991
  - [Filed] Clarify whether the `datalist` mapping is for the element or its suggestions popup - https://github.com/w3c/html-aam/issues/622

#### WPT: No testdriver.js method for sequential navigation
- https://issues.chromium.org/issues/578080491
- Settled initial scope, forward/backward only with focus order as a separate setting
- Compared the Chromium prototype against Tab on 239 existing focus tests with identical results except one test
- Proposed adding a WebDriver extension command to HTML (https://github.com/whatwg/html/issues/4151#issuecomment-7020100790), waiting on replies from Mozilla and WebKit

#### WPT: Add ability to test with popup blocker enabled
- https://issues.chromium.org/issues/576696063
- Chose a WebDriver Classic command defined in HTML, currently drafting the spec text
- Gathered evidence for an explainer, found that all three engines already test popup blocking privately

#### WPT: Payment Request API requires mock payments to automate tests
- https://issues.chromium.org/issues/576696062
- Background research
- Drafted a design to automate the manual tests, a test-only payment app plus WebDriver commands for each user action

#### WPT: Web initiated downloads not possible to test for
- https://issues.chromium.org/issues/570039623
- [In Review, One Approval] [testdriver] Add test_driver.bidi.browsing_context download events - https://github.com/web-platform-tests/wpt/pull/63999

#### WPT: Spelling and Grammar error tests need WPT infra support
- https://issues.chromium.org/issues/40288147
- WebDriver proposal (https://github.com/w3c/webdriver-bidi/issues/1162) is on the December 9th WebDriver meeting agenda

#### Support native find-in-page in WPT
- https://issues.chromium.org/issues/492228028
- Moving forward
  - https://crrev.com/c/8700338 is WIP
  - The proposal for updates (https://github.com/w3c/webdriver-bidi/issues/1157#issuecomment-6580843713) is still waiting. I added a more concrete proposal with a draft change, and pinged people, but got no response.

#### Installable web apps in WPT
- https://issues.chromium.org/issues/494012779
- No progress

#### Make it possible to test classic scrollbars
- https://issues.chromium.org/issues/570412107
- https://crrev.com/c/8549633 is landed
- Changes to testdriver and/or other automation layers are pending

#### Timeouts in aamtests
- https://issues.chromium.org/issues/565453068
- No progress but the task is now on other people

#### Automate Notifications API
- https://issues.chromium.org/issues/576760752
- Moving forward
  - https://crrev.com/c/8815926 is landed
  - https://crrev.com/c/8775914 is on review

#### Automate clicks in tests
- https://issues.chromium.org/issues/570354842
- No progress
  - https://github.com/web-platform-tests/wpt/pull/64033 is still on review

#### WPT reftests for HDR and wide gamut color
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Henri Sivonen approved the RFC on Nov 18. The PR remains open.

#### Mock devices for getUserMedia() tests
- [Merged] [DevTools] Wait for mock camera registration before replying - https://chromium-review.googlesource.com/c/chromium/src/+/8609547
- [In Progress] Patch 1: Retire capture sources when a virtual camera disconnects.
  - Updated the capture service to close the old source and its subscriptions before another camera reuses the same ID.
- [In Progress] Patch 2: Add the experimental CDP command `Browser.removeMockCamera`.

#### Page zoom / device pixel ratio testing
- [Merged] WPT PR #59265 - https://github.com/web-platform-tests/wpt/pull/59265 : WPT `testharness.js` tests can now use `set_viewport()` to set the viewport size or device pixel ratio (DPR).
- [In Progress] Drafted two image tests using `set_viewport()`.
  - One checks that an `<img>` selects the 2x `srcset` candidate at DPR 1.25. The other checks that a 100 × 50 image renders at 100 × 50 CSS pixels at DPR 2.


## November 2 - Nov 15 2026 (weeks 45-46)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

Hello, this is a report covering weeks 45-46. Of highlight, the fallback fix for the aamtests timeouts was merged, the click automation work moved forward with two Chromium CLs landed, the WebDriver BiDi proposal for navigating with "browser UI" user involvement was approved, and the HTML-AAM AT-SPI tests are approved pending spec changes.

### Support native find-in-page in WPT
- https://issues.chromium.org/issues/492228028
- No progress
  - The proposal for updates (https://github.com/w3c/webdriver-bidi/issues/1157#issuecomment-6580843713) stays with no reactions

### Installable web apps in WPT
- https://issues.chromium.org/issues/494012779
- No progress
  - Communicated with Dan Murphy from Google who works on automating PWAs

### Make it possible to test classic scrollbars
- https://issues.chromium.org/issues/570412107
- No progress

### Timeouts in aamtests
- https://issues.chromium.org/issues/565453068
- Minimal fix is deployed
  - The fallback solution https://github.com/web-platform-tests/wpt/pull/64260 is merged, now waiting for confirmation that it helped
  - The better one (fix the image used by CI) depends on other people and is not moving

### Automate clicks in tests
- https://issues.chromium.org/issues/570354842
- Moving forward
  - https://github.com/web-platform-tests/wpt/pull/64033 is on review
  - Proposed a PoC in Chromium, got positive feedback, prepared a design document, addressed feedback, in parallel worked on the actual solution
  - https://crrev.com/c/8726991 is the PoC (will be abandoned)
  - https://crrev.com/c/8754719 is landed
  - https://crrev.com/c/8754763 is landed
  - https://crrev.com/c/8815926 is on review
  - https://crrev.com/c/8775914 is WIP

### WPT: No way to force a certain orientation angle
- [Fixed] https://issues.chromium.org/issues/568011884
- [Merged] Re-enable generic-sensor screen referenceFrame test - https://github.com/web-platform-tests/wpt/pull/63425

### WPT: Cannot test browser-initiated reload
- https://issues.chromium.org/issues/568079742
- [Approved] Navigate with "browser UI" user involvement - #1180 - https://github.com/w3c/webdriver-bidi/pull/1180

### WPT: Prevent duplication between HTML-AAM and Core-AAM tests
- https://issues.chromium.org/issues/574059443
- [In Review, Approved pending spec changes] aamtests: Add HTML-AAM AT-SPI element tests - https://github.com/web-platform-tests/wpt/pull/65050
- [Superseded by above after review] aamtests: Add assert_role_mapping() to reuse Core-AAM role checks - https://github.com/web-platform-tests/wpt/pull/64661

### WPT: No testdriver.js method for sequential navigation
- https://issues.chromium.org/issues/578080491
- Multiple prototypes complete, assessing tradeoffs and initial scope
- Reached agreement with Vladimir Levin from Chromium team on overlapping parts of our work

### WPT: Add ability to test with popup blocker enabled
- https://issues.chromium.org/issues/576696063
- Background research and probe of current engine behavior with popup blocking configurations

### WPT reftests for HDR and wide gamut color
- WPT-side RFC and standardization:
  - [Blocked on review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Awaits further feedback.

### Mock devices for getUserMedia() tests
- [In Review] [DevTools] Wait for mock camera registration before replying - https://chromium-review.googlesource.com/c/chromium/src/+/8609547
  - Addressed review feedback by making the service explicitly fail pending registrations during shutdown. This preserves the existing shutdown order and device enumeration behavior. Added coverage for shutdown and simplified the registration tests.

### Page zoom / device pixel ratio testing
- [Blocked on review] WPT PR #59265 (https://github.com/web-platform-tests/wpt/pull/59265): Still waiting for a response.
  - [testdriver] Expose BiDi browsingContext.setViewport to regular WPT tests
  - I addressed the previous review feedback and requested another review of the updated code, but have not received a response yet. Help getting a follow-up review would be appreciated so the PR can move forward.


## October 19 - Nov 1 2026 (weeks 43-44)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

Hello, this is a report covering weeks 43-44. Of highlight, native find-in-page support landed upstream, the TLS testing RFC was updated and sent for review, new testdriver commands were added for terminating service workers and delivering push messages, and work progressed on the aamtests timeouts, click automation, and the WPT RFC for HDR and wide gamut color reftests.

### WPT reftests for HDR and wide gamut color
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Continued addressing reviewer feedback and refining the proposal.
    - Refined fuzzy-comparison rules for different bit depths and clarified `HTML` and `.ini` annotations.
    - Clarified that the comparison rules could also support `AVIF` tests, while keeping `JPEG XL` as the first use case.
    - Added a requirement for future gain-map tests and their references to use the same target HDR headroom. Gain-map testing remains follow-up work.

### Mock devices for getUserMedia() tests
- [In Review] [DevTools] Wait for mock camera registration before replying - https://chromium-review.googlesource.com/c/chromium/src/+/8609547
  - Implemented `Browser.addMockCamera` waits for the video capture service to confirm registration before reporting success.
  - Addressing review feedback to reject duplicate camera IDs without replacing existing cameras or interrupting pending registrations. Also refining service-disconnection handling and updating the related tests.

### Page zoom / device pixel ratio testing
- [In Review] [testdriver] Expose BiDi browsingContext.setViewport to regular WPT tests - https://github.com/web-platform-tests/wpt/pull/59265: Requested another review of the updated code after addressing the previous feedback. Awaiting a response.

### Support native find-in-page in WPT
- https://issues.chromium.org/issues/492228028
- https://crrev.com/c/8480434 is landed, the first edition of the feature is complete in the upstream
- Attended the discussion at TPAC and got feedback: to be worth being supported in the automation, commands should return results that could be used by general purpose applications.
- Prototyped the next step: return results of a find operation

### Installable web apps in WPT
- https://issues.chromium.org/issues/494012779
- No progress

### Make it possible to test classic scrollbars
- https://issues.chromium.org/issues/570412107
- https://crrev.com/c/8549633 has progressed a bit but is still on review

### Timeouts in aamtests
- https://issues.chromium.org/issues/565453068
- Investigated the problem, did some experiments, identified the main reason of slow startup, asked the Chrome team to update VM images
- Proposed a fallback, https://github.com/web-platform-tests/wpt/pull/64260 is on review

### Automate clicks in tests
- https://issues.chromium.org/issues/570354842
- https://github.com/web-platform-tests/wpt/pull/64033 is on review

### Cannot test TLS or TLS-adjacent platform features
- https://issues.chromium.org/issues/489734010
- Updated the RFC with the review feedback and sent it for review: https://github.com/web-platform-tests/rfcs/pull/247
- Rebased and squashed the prototype on https://github.com/eerii/wpt/tree/tls-rfc-prototype. Fixed the certificate matrix for the WPT CA name constraints, moved the profiles to permitted hosts, made the default profile use the pregenerated leaf, and made the not yet valid leaf time bounded.
- Prepared two follow up candidates for the hotlist, Chromium CA trust for negative certificate tests (https://issues.chromium.org/u/1/issues/581081400) and TLS record layer faults (https://issues.chromium.org/u/1/issues/581081905).

### Exposing vendor specific API for testing (e.g. terminateServiceWorker)
- https://issues.chromium.org/issues/576728230
- Added `test_driver.terminate_service_worker(scope)` with a browser wide fallback, the Chromium `ServiceWorker.stopWorkerForScope` command, and the ChromeDriver `DELETE /session/{id}/serviceworker` route. The tests cover restart and scope isolation.
- The WPT PR is open at https://github.com/web-platform-tests/wpt/pull/64581 and the Chromium CL is uploaded at https://crrev.com/c/8713098.

### Infrastructure needs for testing the Push API
- https://issues.chromium.org/issues/576760751
- Added `test_driver.deliver_push_message(scope, data)` and the Chromium `ServiceWorker.deliverPushMessageForScope` command. This removes the need for a push service or the internal registration ID.
- Start working on browser tests.

### Cross-browser example for testing forced orientation angles
- https://issues.chromium.org/issues/568011884
- Merged https://github.com/web-platform-tests/wpt/pull/63425 which re-enables test with forced screen orientation angle using `test_driver.bidi.emulation.set_screen_orientation_override`

### Add download events to testdriver
- https://issues.chromium.org/issues/570039623
- Opened PR that adds `test_driver.bidi.browsing_context` download events: https://issues.chromium.org/issues/570039623



## October 5 - 18 2026 (weeks 41-42)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary
This is a report covering weeks 41-42. Of highlight, reviewer feedback on the WPT RFC for HDR and wide gamut color reftests was addressed with several proposal revisions, the CL isolating mock camera IDs between CDP sessions landed, the TLS testing RFC was updated after internal review, and work started on making classic scrollbars testable.

Sheet: https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Support native find-in-page in WPT
- Almost no progress since previous report
  - https://crrev.com/c/8480434 is still on review, I pinged the reviewers but did not yet get the approval
  - Got in touch with the WPT community, registered for TPAC where they plan a meeting to discuss proposals, and there will be a point related to this issue

### Installable web apps in WPT
- Participated in some discussions in WPT and W3C communities

### Make it possible to test classic scrollbars
- https://crrev.com/c/8549633 is on review

### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Investigated the reviewer feedback and prepared revisions to the proposal.
    - [Done] Clarified the distinction between input formats covered by tests and supported screenshot output color spaces, including a proposed PQ reference white of 203 nits.
    - [Done] Revised the capture path description to accommodate both WebDriver Classic and WebDriver BiDi, and opened WebDriver Classic issue #1978 (https://github.com/w3c/webdriver/issues/1978)
    - [Done] Clarified the required rendering setup and capture-error handling, distinguishing unsupported or invalid captures from rendering failures.
    - [WIP] Refining the fuzzy comparison proposal, including comparison units, differing-pixel counts, alpha handling, and test annotations
- Chromium implementation:
  - The following CLs need further updates to address the RFC feedback:
    - viz: Add a destination color space to copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8417022
    - viz: Preserve Display-P3 in intermediate copy draws - https://chromium-review.googlesource.com/c/chromium/src/+/8435476
    - content: Carry the requested color space through surface screenshots - https://chromium-review.googlesource.com/c/chromium/src/+/8499715
    - DevTools: Allow requesting a color space for PNG screenshots - https://chromium-review.googlesource.com/c/chromium/src/+/8499775

### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
- [Landed] Isolate mock camera IDs between CDP sessions - https://chromium-review.googlesource.com/c/chromium/src/+/8505976
- [WIP] [DevTools] Preserve mock cameras when the same ID is added again - https://chromium-review.googlesource.com/c/chromium/src/+/8609547

### Cannot test TLS or TLS-adjacent platform features
- https://issues.chromium.org/issues/489734010
- Address internal review feedback for the RFC for this change.
- Update the prototype to match the new changes in the RFC. Added a few fixes for found bugs.


## Sept 21 - October 4 2026 (weeks 39-40)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

This is a report covering weeks 39-40. Of highlight, DevTools support for native find-in-page landed in Chromium, `test_driver.navigate_to()` and the script-closable test were merged, resolving the session history testability issue, the UDPSocket multicast test was merged and enabled in content_shell, and work continued on the color-managed screenshot capture path and mock camera isolation between CDP sessions.

Sheet: https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Support native find-in-page in WPT
- DevTools support in Chromium is landed, one follow-up CL (not part of the original scope) is on review
  - [ MERGED ] https://crrev.com/c/8383239
  - [ MERGED ] https://crrev.com/c/8426044
  - [ REVIEW ] https://crrev.com/c/8480434
- Prototyped the WebDriver spec locally, but this is not yet approved by the working group, so cannot send a PR at this moment

### Installable web apps in WPT
- Mostly stale, did some minor research, commented some discussions

### Session history check for whether a browsing context is script-closable is not testable
- [Fixed] https://issues.chromium.org/issues/492218536
- [In Progress, Non-blocking] Spec discussion threads in WebDriver classic (https://github.com/w3c/webdriver/issues/1972) and WebDriver BiDi (https://github.com/w3c/webdriver-bidi/issues/859)
- [Merged] Add test_driver.create_window() - https://github.com/web-platform-tests/wpt/pull/62103
- [Merged] Add test_driver.navigate_to() - https://github.com/web-platform-tests/wpt/pull/62198
- [Merged] Test script-closable - https://github.com/web-platform-tests/wpt/pull/63055

### Testing browser-initiated navigation
- https://issues.chromium.org/issues/489734255
- [Merged] Add test_driver.navigate_to() - https://github.com/web-platform-tests/wpt/pull/62198

### Spelling and Grammar error tests need WPT infra support
- https://issues.chromium.org/issues/40288147
- [Complete] Write explainer - https://github.com/Igalia/explainers/blob/main/force-spelling-grammar-markers/README.md
- [Merged] Add experimental setTextMarker and clearTextMarkers commands, Chromium CL - https://chromium-review.googlesource.com/c/chromium/src/+/8359795
- [In progress, blocked by external review] Seek plan approval from WebKit for tentative testdriver commands
- [Draft, Blocked by above] Add testdriver.set_test_marker and clear_text_markers - https://github.com/web-platform-tests/wpt/pull/62922

### Multicast UDP Support in wpt
- [Fixed] https://issues.chromium.org/issues/489736859
- [Merged] PR "Add UDPSocket multicast test" - https://github.com/web-platform-tests/wpt/pull/62684
- [Merged] CL "Run UDPSocket multicast in content_shell" - https://chromium-review.googlesource.com/c/chromium/src/+/8490311

#### Testing for non-standard Ports
- https://issues.chromium.org/issues/489735777
- [In Review] PR "Fetch: make the bad ports test observe blocked requests" - https://github.com/web-platform-tests/wpt/pull/62882

### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Followed up to request further review and recently received feedback. Currently investigating how to address the feedback in the next revision.
- Chromium implementation:
  - Continued implementing the Chromium-side color-managed screenshot capture path as a series of dependent CLs for review.
    - viz: Add a destination color space to copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8417022
    - viz: Preserve Display-P3 in intermediate copy draws - https://chromium-review.googlesource.com/c/chromium/src/+/8435476
    - content: Carry the requested color space through surface screenshots - https://chromium-review.googlesource.com/c/chromium/src/+/8499715
    - DevTools: Allow requesting a color space for PNG screenshots - https://chromium-review.googlesource.com/c/chromium/src/+/8499775

### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
- Shared the Mock Capture Device Automation in Chromium design document (https://docs.google.com/document/d/1nOD_dlQXCQhccRGw2d9jmeFD1u_g2ORc4hMRW7f7Ew0/edit?tab=t.0#heading=h.7nki9mck5t64) on chromium-design-doc to request broader feedback.
- [WIP] Isolate mock camera IDs between CDP sessions - https://chromium-review.googlesource.com/c/chromium/src/+/8505976 : Prepared an initial follow-up patch to give mock-camera device IDs a separate namespace for each CDP session.

## September 7 - 20 2026 (weeks 37-28)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

This is a report covering weeks 37-38. Of highlight, a basic prototype proving the feasibility of a companion Rust tool for TLS testing was completed and the RFC drafted, the find-in-page work in Chrome DevTools continued through review with several dependent CLs, and `test_driver.create_window()` for the script-closable session history work was merged.
 
### Cannot test TLS or TLS-adjacent platform features
- https://issues.chromium.org/issues/489734010
- Write basic prototype that proves feasibility of a small companion tool for wpt written in Rust using the `rustls` library:
  - Create a rust TLS server - https://github.com/web-platform-tests/wpt/commit/0720301251eb0b61f8d9ff7cdbb1910f784e2ee4
  - Generate various TLS profile certificates from WPT - https://github.com/web-platform-tests/wpt/commit/fd742a25055ca9060e320f08979f324f8ae3e157
  - Prototype how the installation of the tool could look like - https://github.com/web-platform-tests/wpt/commit/bd2d8c10ff5c77e10304daa4a6b5c2d4901e1151
  - Add the rust server to wpt serve - https://github.com/web-platform-tests/wpt/commit/e39e71bde135be284e741008829b24089af4a848
  - Add the rust server to wpt run - https://github.com/web-platform-tests/wpt/commit/9bb75432b934193cc13182230888fbdf88297b69
- Write the RFC for this change and start internal review
### Find-in-page in Chrome DevTools
- Work is in progress
- Main CL (https://crrev.com/c/8383239) is under review, got quite a few comments and sent some commits. So far only two LGTMs (one nominal one and one essential) of five.
  - First CL (https://crrev.com/c/8298438) (implementation at Blink level) is likely going to be abandoned
  - One part of the work was originally proposed as a follow-up CL (https://crrev.com/c/8411430) but then got merged into the main one
  - One more follow-up CL (https://crrev.com/c/8426044) is proposed to optimise notification interfaces
- W3C issue (https://github.com/w3c/webdriver-bidi/issues/1157) (WebDriver BiDi proposal) got a few comments, in general considered positive, and what happens in Chromium CLs is consistent with that
### Support for installable web applications
- Slow work on preparing the initial proposal of the general approach.
### Session history check for whether a browsing context is script-closable is not testable
- https://issues.chromium.org/issues/492218536
- [In Progress, Non-blocking] Spec discussion threads in WebDriver classic (https://github.com/w3c/webdriver/issues/1972) and WebDriver BiDi (https://github.com/w3c/webdriver-bidi/issues/859)
- [Merged] Add test_driver.create_window() - https://github.com/web-platform-tests/wpt/pull/62103
- [In Review] Add test_driver.navigate_to() - https://github.com/web-platform-tests/wpt/pull/62198
- [Complete] Write initial draft of tests
- [Blocked by navigate_to and create_window PRs] Open PR for tests
- Tangential work:
  - Discussion on a Bugzilla issue related to the wpt preferences profile (https://bugzilla.mozilla.org/show_bug.cgi?id=1938147)
  - Opened a CRBug for non-initial about:blank issue (https://issues.chromium.org/issues/552741963) uncovered while authoring tests
### Testing browser-initiated navigation
- https://issues.chromium.org/issues/489734255
- [In Progress] This will be addressed as a secondary effect of Step 2 above.
### Spelling and Grammar error tests need WPT infra support
- https://issues.chromium.org/issues/40288147
- [Complete] Write explainer - https://github.com/Igalia/explainers/blob/main/force-spelling-grammar-markers/README.md
- [Merged] Add experimental setTextMarker and clearTextMarkers commands, Chromium CL - https://chromium-review.googlesource.com/c/chromium/src/+/8359795
- [In progress] Seek plan approval from WebKit for tentative testdriver commands
### Multicast UDP Support in wpt
- https://issues.chromium.org/issues/489736859
- [In Review, approved by Chromium owner] PR "Add UDPSocket multicast test" - https://github.com/web-platform-tests/wpt/pull/62684
### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242): Awaiting detailed feedback.
- Chromium implementation:
  - Continued implementing the Chromium-side color-managed screenshot capture path as a series of dependent CLs for review.
    - viz: Add a destination color space to copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8417022
      - Added color conversion for both Skia/GPU and software copy output paths while preserving the existing behavior when no destination color space is requested.
      - Added coverage for color-space conversion, scaled and unscaled software copies, supported and unsupported configurations, and Mojo serialization.
    - Implemented and refined the follow-up CL for preserving Display-P3 colors through intermediate render passes.
      - Kept Display-P3 copy rendering separate from ordinary display rendering and fixed unsafe reuse of GPU render pass backings when switching back to ordinary rendering.
      - Added regression coverage for backing reuse with P3 and mixed working spaces, and strengthened backdrop filter tests.
### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
- [In Review] Mock Capture Device Automation in Chromium design document - https://docs.google.com/document/d/1nOD_dlQXCQhccRGw2d9jmeFD1u_g2ORc4hMRW7f7Ew0/edit?tab=t.0#heading=h.7nki9mck5t64
  - Addressed security feedback around resource exhaustion from creating excessive mock cameras


## August 24 - September 6 2026 (Weeks 35-36)

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

This is a report covering weeks 35-36. Of highlight, the WPT RFC for non-sRGB/HDR screenshot reftests received an approval and the end-to-end Display-P3/PNG reftest path was tested across Chromium, chromium-bidi, and WPT, the experimental CDP `Browser.addMockCamera` command landed, and new investigations began on TLS platform feature testing, native find-in-page support, and PWA installation testing.

### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242) has received an approval. Ms2ger shared that the proposal was discussed at the WPT RFC meeting, where people were generally happy with the concept. The details are now awaiting review.
  - The WebDriver BiDi proposal (https://github.com/w3c/webdriver-bidi/issues/1114) remains open and is still awaiting feedback and discussion.
- Chromium implementation feasibility:
  - Integrated changes across Chromium, chromium-bidi mapper, WebDriver BiDi, and WPT, and tested the initial 8-bit Display-P3/PNG reftest path end to end.
    - Initial 8-bit Display-P3/PNG feasibility path in two dependent Chromium CLs:
      - [POC] Add a destination color space to Viz copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8174224
      - [POC] Prototype top-level Display-P3 screenshot capture - https://chromium-review.googlesource.com/c/chromium/src/+/8181686
    - chromium-bidi mapper: [POC] forward screenshot colorSpace to CDP - https://chromium-review.googlesource.com/c/chromium/src/+/8365244
    - WebDriver BiDi: https://github.com/w3c/webdriver-bidi/commit/57d1775863e5f73b036e8f9727b7f172b6821bb7
    - WPT: https://github.com/Minju-kim-igalia/wpt/commit/ed1211e7ff78ad32cd0a3dbf67547960411143c3

### Page zoom / device pixel ratio testing
- https://issues.chromium.org/issues/489737943
- [In Review] [testdriver] Expose BiDi browsingContext.setViewport to regular WPT tests - https://github.com/web-platform-tests/wpt/pull/59265
  - Updated `set_viewport` to use the current `promise_test` object for automatic cleanup.

### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
- Continued Chromium-side work for WPT getUserMedia() mock-device support:
  - [Landed] Implemented an experimental CDP `Browser.addMockCamera` command:
    - Add Browser.addMockCamera DevTools command - https://chromium-review.googlesource.com/c/chromium/src/+/8213640
  - Drafted the Mock Capture Device Automation in Chromium design document (https://docs.google.com/document/d/1nOD_dlQXCQhccRGw2d9jmeFD1u_g2ORc4hMRW7f7Ew0/edit) for ChromeDriver/WebDriver and WPT integration.

### Cannot test TLS or TLS-adjacent platform features
- https://issues.chromium.org/issues/489734010
- Finished basic prototype that proves feasibility of a small companion tool for wpt written in Rust using the `rusttls` library.
- Start writing an RFC proposing this change.

### Support for native find-in-page
- Proposal to WebDriver BiDi - https://github.com/w3c/webdriver-bidi/issues/1157
- CL to Chromium - https://chromium-review.googlesource.com/c/chromium/src/+/8298438
- Now waiting for response in the above

### Support for PWA installations
- Currently in the investigation phase, spoke to some people internally and in the external WPT matrix room
- Will continue sharing findings and ideas internally

### Session history check for whether a browsing context is script-closable is not testable
- https://issues.chromium.org/issues/492218536
- [In Progress, Non-blocking] Spec discussion threads in WebDriver classic (https://github.com/w3c/webdriver/issues/1972) and WebDriver BiDi (https://github.com/w3c/webdriver-bidi/issues/859)
- [In Review, Bumped] Add test_driver.create_window() - https://github.com/web-platform-tests/wpt/pull/62103
- [In Review] Add test_driver.navigate_to() - https://github.com/web-platform-tests/wpt/pull/62198
- [Complete] Write initial draft of tests
- [Blocked by navigate_to and create_window PRs] Open PR for tests
- Tangential work:
  - Discussion on a Bugzilla issue related to the wpt preferences profile (https://bugzilla.mozilla.org/show_bug.cgi?id=1938147)
  - Opened a CRBug for non-initial about:blank issue (https://issues.chromium.org/issues/552741963) uncovered while authoring tests

### Testing browser-initiated navigation
- https://issues.chromium.org/issues/489734255
- [In Progress] This will be addressed as a secondary effect of Step 2 above.

### Spelling and Grammar error tests need WPT infra support
- https://issues.chromium.org/issues/40288147
- [Complete] Write explainer - https://github.com/Igalia/explainers/blob/main/force-spelling-grammar-markers/README.md
- [In Review] Add experimental setTextMarker and clearTextMarkers commands, Chromium CL - https://chromium-review.googlesource.com/c/chromium/src/+/8359795
- [In progress] Seek plan approval from WebKit for tentative testdriver commands

## Aug 10 - Aug 23, 2026 (Weeks 33-34)

## SOCBB WPT Infra Igalia Status Updates Weeks 33-34

**Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Summary

Of highlight in the WPT infra work from the last two weeks, the WPT RFC for non-sRGB/HDR screenshot reftests received an approval, work continued on the CDP `Browser.addMockCamera` command for getUserMedia() mock-device support, and initial investigation began on testability gaps around TLS platform features, browser-initiated navigation, and native find-in-page support.

Sheet: https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
- Review, improvements and polish of the WPT side patch: https://github.com/web-platform-tests/wpt/pull/61879
- WPT-side RFC and standardization:
  - [In Review] WPT RFC PR #242 (https://github.com/web-platform-tests/rfcs/pull/242) has received an approval.
  - The WebDriver BiDi proposal (https://github.com/w3c/webdriver-bidi/issues/1114) remains open and is still awaiting feedback and discussion.
- Chromium implementation feasibility:
  - Continued refining the initial 8-bit Display-P3/PNG feasibility path in two dependent Chromium CLs:
    - [POC] Add a destination color space to Viz copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8174224
    - [POC] Prototype top-level Display-P3 screenshot capture - https://chromium-review.googlesource.com/c/chromium/src/+/8181686
  - Continued working on the chromium-bidi mapper change.

### Cannot test TLS or TLS-adjacent platform features
- https://issues.chromium.org/issues/489734010
- Start investigating and drafting a prototype. This needs a more detailed RFC that takes into account how to design the tool that tests TLS and what language to use.

### Native find-in-page support
- Started working on adding support for native find-in-page, currently investigating.

### Session history check for whether a browsing context is script-closable is not testable
- https://issues.chromium.org/issues/492218536
- Step 0: [In Progress, Non-blocking] Spec discussion threads in WebDriver classic (https://github.com/w3c/webdriver/issues/1972) and WebDriver BiDi (https://github.com/w3c/webdriver-bidi/issues/859)
- Step 1: [Review] Add test_driver.create_window() - https://github.com/web-platform-tests/wpt/pull/62103
- Step 2: [In Progress] Add test_driver.navigate_to()
- Step 3: [Blocked by 1 & 2] Write test

### Testing browser-initiated navigation
- https://issues.chromium.org/issues/489734255
- [In Progress] This will be addressed as a secondary effect of Step 2 above.

### Page zoom / device pixel ratio testing
- https://issues.chromium.org/issues/489737943
- [In Review] [testdriver] Expose BiDi browsingContext.setViewport to regular WPT tests - https://github.com/web-platform-tests/wpt/pull/59265
  - Received additional reviewer feedback that viewport restoration should be handled by the API rather than repeated by each caller
  - Working on a cleanup design that preserves the generic `set_viewport` API while ensuring that viewport overrides are restored at the appropriate test boundary.

### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
- Continued Chromium-side work for WPT getUserMedia() mock-device support:
  - [In Review] Implemented an experimental CDP `Browser.addMockCamera` command:
    - Add Browser.addMockCamera DevTools command - https://chromium-review.googlesource.com/c/chromium/src/+/8213640
    - Registered mock cameras in the shared browser-wide video-capture device list and tied their lifetime to the creating DevTools session.
    - Investigated a macOS crash that occurs after Browser.addMockCamera succeeds, when getUserMedia() starts frame delivery through the shared-memory virtual-device path.
  - Continued working on finalizing the Chromium CL and establishing the CDP command as the internal bridge for ChromeDriver/WebDriver and WPT integration.

## Jul 27, 2026 – Aug 9, 2026 (Weeks 31-32)

### Summary
This is a report covering weeks 31-32. Of highlight, the WPT RFC for non-sRGB/HDR screenshot reftests was opened for review, two proof-of-concept Chromium CLs for Display-P3 screenshot capture were prototyped, and a switch to use only virtual video capture devices for getUserMedia() mock-device support was landed.

* **Spreadsheet:** https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing

### Topics & Tasks

#### WPT reftests for HDR and wide gamut color
- https://issues.chromium.org/issues/483413433
  - WPT-side RFC and standardization:
    - [Ready for review] Opened the WPT RFC PR (https://github.com/web-platform-tests/rfcs/pull/242) for non-sRGB/HDR screenshot reftests after completing the internal review.
    - The WebDriver BiDi proposal (https://github.com/w3c/webdriver-bidi/issues/1114) remains open and is still awaiting feedback and discussion.
    - Create PNG validator for color comparison: https://github.com/web-platform-tests/wpt/pull/61879
    - Prevent fuzzy comparison for high bit depth: https://github.com/web-platform-tests/wpt/pull/61879
  - Chromium implementation feasibility:
    - Implemented the initial 8-bit Display-P3/PNG feasibility path in two dependent Chromium CLs:
      - [POC] Add a destination color space to Viz copy output - https://chromium-review.googlesource.com/c/chromium/src/+/8174224
      - [POC] Prototype top-level Display-P3 screenshot capture - https://chromium-review.googlesource.com/c/chromium/src/+/8181686
    - The current prototype is limited to the initial `display-p3` / `image/png`
    - Continue refining the Chromium compositor/Viz capture path, experimental CDP support, corresponding Chromium tests and the `chromium-bidi` mapper change.
  - JPEG XL tests:
    - Add reftest for animated `<img>` - https://github.com/web-platform-tests/wpt/pull/61685
    - Test image rendering using CSS - https://github.com/web-platform-tests/wpt/pull/61686

#### Page zoom / device pixel ratio testing
- https://issues.chromium.org/issues/489737943
  - The status remains unchanged: the related WPT PR has two approvals and is awaiting one additional approval.
  - [In Review] [testdriver] Expose BiDi browsingContext.setViewport to regular WPT tests - https://github.com/web-platform-tests/wpt/pull/59265

#### Mock devices for getUserMedia() tests
- http://crbug.com/489736656
  - Continued Chromium-side work for WPT getUserMedia() mock-device support:
    - [Landed] Add switch to use only virtual video capture devices - https://chromium-review.googlesource.com/c/chromium/src/+/8181527
      - When `--video-capture-use-virtual-devices-only` enabled, `VirtualDeviceEnabledDeviceFactory` is created without an underlying device factory, so only registered virtual cameras are exposed to the page.
      - Added coverage for the factory-without-an-underlying-device case and service-level device exposure.
    - [In Review] Implemented an experimental CDP `Browser.addMockCamera` command:
      - Add Browser.addMockCamera DevTools command - https://chromium-review.googlesource.com/c/chromium/src/+/8213640
      - Builds on the previously landed `MockCameraDevice` and `MockCaptureDeviceController` helpers.
      - Adds command plumbing, browser-test coverage, and cleanup for cameras created through the command.
---


## Jul 16, 2026 – Jul 30, 2026 (Weeks 29–30)

* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/edit?usp=sharing)

### Summary
Progress was made in WPT reftests for HDR and wide gamut color, page zoom / device pixel ratio testing, and mock devices for `getUserMedia()` tests.

### Topics & Tasks

#### WPT Reftests for HDR and Wide Gamut Color
* **Tracking Issue:** [Chrome Bug 483413433](https://issues.chromium.org/issues/483413433)
* **WebDriver BiDi Standardization Proposal (non-sRGB/HDR screenshots):**
  * Updated WebDriver BiDi proposal to align with an encoded-image-first approach: [WebDriver BiDi Issue 1114](https://github.com/w3c/webdriver-bidi/issues/1114). Awaiting feedback/discussion.
* **Implementation Feasibility & Integration Plan (Chromium + WPT Infra):**
  * *(Internal review in progress)* WPT-side RFC draft for runner changes needed to consume non-sRGB/HDR screenshots.
  * Incorporated Interop JPEG XL feedback ([Interop JPEG XL Issue 2](https://github.com/web-platform-tests/interop-jpegxl/issues/2)) into the main design.
  * Finalized `reftest-color-space` as root-test metadata applying to the complete reference graph.
  * Scoped `display-p3/image/png` as the first end-to-end combination.
  * Kept exact comparison for the initial path, while allowing tightly bounded fuzzy comparison for JPEG XL cases where decoding is not bit-exact.
* **Pull Requests & Commits:**
  * **[ MERGED ]** Add fuzzy matching to specific `jpegxl` tests: [WPT PR 61191](https://github.com/web-platform-tests/wpt/pull/61191)
  * **[ MERGED ]** Add fuzzy matching to `jpegxl/cmyk-basic-conversion-reftest`: [WPT PR 61407](https://github.com/web-platform-tests/wpt/pull/61407)
  * *(Not published yet)* Add support for `reftest-color-space`: [Commit e69f657](https://github.com/eerii/wpt/commit/e69f657ec01cde134379cb09bd1fc3bcd5d7175d)
  * *(Not published yet)* Pass `reftest-color-space` to WebDriver BiDi screenshots: [Commit 9dd7176](https://github.com/eerii/wpt/commit/9dd717659adb0763a4bf7955823f84bee06f6ce1)
  * Drafted a validator for color-preserving comparison.

#### Page Zoom / Device Pixel Ratio Testing
* **Tracking Issue:** [Chrome Bug 489737943](https://issues.chromium.org/issues/489737943)
* **[ IN REVIEW ]** Expose BiDi `browsingContext.setViewport` to regular WPT tests: [WPT PR 59265](https://github.com/web-platform-tests/wpt/pull/59265)
  * Addressed reviewer feedback: moved test to `infrastructure/testdriver/bidi/browsing_context/` and metadata to corresponding `infrastructure/metadata/` path.
  * Removed additional rendering wait after review discussion and updated metadata to use per-subtest expectations.
  * Declarative DPR mechanism suggested as possible follow-up work.

#### Mock Devices for `getUserMedia()` Tests
* **Tracking Issue:** [Chrome Bug 489736656](http://crbug.com/489736656)
* **[ IN PROGRESS ]** Implement virtual-device-only mode in `VirtualDeviceEnabledDeviceFactory` with unit tests: [Chromium CL 8137140](https://chromium-review.googlesource.com/c/chromium/src/+/8137140)

---

## Jul 2, 2026 – Jul 16, 2026 (Weeks 27–28)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository to enhance cross-platform testing for Chromium features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Summary
Incorporated `interop-jpegxl` feedback into the WPT-side RFC draft and landed the mock camera backend patch.

### Topics & Tasks

#### WPT Reftests for HDR and Wide Gamut Color
* **Tracking Issue:** [Chrome Bug 483413433](https://issues.chromium.org/issues/483413433)
* **Interop JPEG XL Input:** [Interop JPEG XL Issue 2](https://github.com/web-platform-tests/interop-jpegxl/issues/2)
  * Priorities clarified: wide-gamut SDR automation starting with Adobe RGB / Display-P3 / Rec.2020; initial HDR targets focusing on PQ / HLG; gain maps reserved for later.
  * **[ DONE ]** Incorporated feedback into WPT-side RFC draft.
* **WebDriver BiDi Proposal:** [WebDriver BiDi Issue 1114](https://github.com/w3c/webdriver-bidi/issues/1114) (Awaiting feedback).

#### Page Zoom / Device Pixel Ratio Testing
* **Tracking Issue:** [Chrome Bug 489737943](https://issues.chromium.org/issues/489737943)
* **[ IN REVIEW ]** Expose BiDi `browsingContext.setViewport` to regular WPT tests: [WPT PR 59265](https://github.com/web-platform-tests/wpt/pull/59265)

#### Mock Devices for `getUserMedia()` Tests
* **Tracking Issue:** [Chrome Bug 489736656](http://crbug.com/489736656)
* **[ DONE ]** Landed mock camera backend patch: [Chromium CL 7991297](https://chromium-review.googlesource.com/c/chromium/src/+/7991297)
  * Added reusable `MockCameraDevice` and `MockCaptureDeviceController` helpers backed by Chromium's virtual device path.
  * Added browser tests for add/remove/reset, `enumerateDevices()` exposure, `devicechange`, exact `deviceId` targeting, and real video frame delivery.
* Investigating follow-up WebDriver/BiDi command integration.

---

## Jun 18, 2026 – Jul 2, 2026 (Weeks 25–26)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Summary
Work continued on the main three tasks, with mock-device support progressing for `getUserMedia()`.

### Topics & Tasks

* **Mock Devices for `getUserMedia()` Tests**
  * **[ IN PROGRESS ]** Finalizing mock camera backend patch before review: [Chromium CL 7991297](https://chromium-review.googlesource.com/c/chromium/src/+/7991297)

---

## Jun 3, 2026 – Jun 18, 2026 (Weeks 23–24)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Topics & Tasks

* **WPT Reftests for HDR and Wide Gamut Color**
  * WebDriver BiDi Proposal: [WebDriver BiDi Issue 1114](https://github.com/w3c/webdriver-bidi/issues/1114)
  * Refining WPT-side RFC draft for runner changes needed for non-sRGB/HDR screenshots.
* **Page Zoom / Device Pixel Ratio Testing**
  * **[ IN REVIEW ]** Expose BiDi `browsingContext.setViewport` to regular WPT tests: [WPT PR 59265](https://github.com/web-platform-tests/wpt/pull/59265)
* **Mock Devices for `getUserMedia()` Tests**
  * **[ DONE ]** Extract reusable mock camera implementation (`mock_camera_device.{h,cc}`). Passed proof tests.
  * **[ DONE ]** Added and validated `MockCaptureDeviceController` for managing add/remove/reset behavior.
  * **[ IN PROGRESS ]** Preparing mock camera backend patch for review.

---

## Apr 22, 2026 – Jun 3, 2026 (Weeks 21–22)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Topics & Tasks

* **WPT Reftests for HDR and Wide Gamut Color**
  * Filed WebDriver BiDi standardization proposal: [WebDriver BiDi Issue 1114](https://github.com/w3c/webdriver-bidi/issues/1114).
  * Continued drafting WPT-side RFC for runner changes.
* **Page Zoom / Device Pixel Ratio Testing**
  * **[ IN REVIEW ]** Expose BiDi `browsingContext.setViewport` to regular WPT tests: [WPT PR 59265](https://github.com/web-platform-tests/wpt/pull/59265)
* **Mock Devices for `getUserMedia()` Tests**
  * **[ DONE ]** Confirmed Chromium runtime virtual camera path supports core mock-device behaviors.
  * **[ DONE ]** Validated runtime virtual camera lifecycle with proof tests.
  * **[ IN PROGRESS ]** Extracting reusable `mock_camera_device.{h,cc}` implementation.

---

## Apr 7, 2026 – Apr 22, 2026 (Weeks 15–16)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Topics & Tasks

* **WPT Reftests for HDR and Wide Gamut Color**
  * Drafted spec direction to extend `browsingContext.captureScreenshot` with `colorSpace` + `pixelFormat` and a deterministic raw pixel output mode (`image/x-raw-rgba`).
  * Drafted WPT RFC outline for `wptrunner` plumbing.
* **Page Zoom / Device Pixel Ratio Testing**
  * **[ WIP ]** Expose BiDi `browsingContext.setViewport` to regular WPT tests: [WPT PR 59265](https://github.com/web-platform-tests/wpt/pull/59265)

---

## Mar 25, 2026 – Apr 7, 2026 (Weeks 13–14)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Topics & Tasks

* **Retrieve Console Output Automatically**
  * **[ DONE ]** Convert console manual tests to BiDi-based automation: [Chromium CL 765732](https://chromium-review.googlesource.com/c/chromium/src/+/765732)
  * **[ WONTFIX ]** Fix `dirxml %s` formatting for Symbols in `entry.text`: [Chromium-BiDi PR 4123](https://github.com/GoogleChromeLabs/chromium-bidi/pull/4123) (Working as intended per BiDi spec; tracked in [WebDriver BiDi Issue 89](https://github.com/w3c/webdriver-bidi/issues/89)).
* **WPT Reftests for HDR and Wide Gamut Color**
  * Opened companion discussion in [Interop JPEG XL Issue 2](https://github.com/web-platform-tests/interop-jpegxl/issues/2).
* **Page Zoom / Device Pixel Ratio Testing**
  * Started investigating testing approaches in WPT.

---

## Mar 11, 2026 – Mar 25, 2026 (Weeks 11–12)

* **Scope:** Analyzing, triaging, and fixing infrastructure issues in the WPT repository to enhance cross-platform testing for Chromium features.
* **Spreadsheet:** [Tracking Sheet](https://docs.google.com/spreadsheets/d/14Q1zF9KocS-S94JBRbDFl3n7ymAZNMhOoFt3HMOJ9R0/)

### Topics & Tasks

* **Retrieve Console Output Automatically**
  * **[ REVIEW ]** Convert console manual tests to BiDi-based automation: [Chromium CL 7657323](https://chromium-review.googlesource.com/c/chromium/src/+/7657323)
  * Verified fix for `console.dirxml()` formatting issue in `chromium-bidi`.
* **WPT Reftests for HDR and Wide Gamut Color**
  * Scoped requirements: HDR/wide-gamut testing requires screenshot changes across specs, Chromium capture/encoding, ChromeDriver/WebDriver, and `wptrunner`.
* **Issue Triaging**
  * Reviewed open `type:untestable` WPT issues and created Chromium candidate tracking issues for script-closable session history checks and native find-in-page search results.
