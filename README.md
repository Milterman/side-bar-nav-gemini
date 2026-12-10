# side-bar-nav-gemini
adobe side bar nav tracking gemini versio


Part 1: Create the 5 Dynamic Data Elements
In your Adobe Tags property, navigate to Data Elements in the left-hand menu and click Add Data Element for each of the five items below.

For all five data elements, configure these base settings:

Extension: Core

Data Element Type: Custom Code

Storage Duration: None (critical—these must evaluate dynamically at the exact moment of each click, not cache stale values)

Click Open Editor, paste the JavaScript snippet, click Save in the code modal, and click Save on the data element.

1. Nav - Clicked Item Text
Extracts the clean text label of the clicked link (Claim history) or accordion button (Benefits, Resources).

JavaScript
var path = (event && event.nativeEvent && event.nativeEvent.composedPath)
  ? event.nativeEvent.composedPath()
  : (event && event.composedPath ? event.composedPath() : []);

var targetEl = null;
for (var i = 0; i < path.length; i++) {
  var el = path[i];
  if (el && el.matches && el.matches('a.slds-nav-vertical__action, button.clims-vertical-nav-section-collapse__summary-action')) {
    targetEl = el;
    break;
  }
}
if (!targetEl && event && event.element) {
  targetEl = event.element.closest('a.slds-nav-vertical__action, button.clims-vertical-nav-section-collapse__summary-action');
}
if (!targetEl) return '';

var titleSpan = targetEl.querySelector('span[title]');
var text = titleSpan ? titleSpan.getAttribute('title') : targetEl.textContent;
return (text || '').trim();

2. Nav - Parent Section
Identifies which collapsible section a sub-link belongs to (Benefits, Savings, Info centre, Resources), or returns Top Level for standalone links (Overview, Make a claim, Contributions, Options for you).

JavaScript
var path = (event && event.nativeEvent && event.nativeEvent.composedPath)
  ? event.nativeEvent.composedPath()
  : (event && event.composedPath ? event.composedPath() : []);

var linkEl = null;
var sectionEl = null;

for (var i = 0; i < path.length; i++) {
  var el = path[i];
  if (!el || !el.matches) continue;
  if (!linkEl && el.matches('a.slds-nav-vertical__action')) {
    linkEl = el;
  }
  if (!sectionEl && el.matches('section.clims-vertical-nav-section-collapse')) {
    sectionEl = el;
    break;
  }
}

if (!linkEl) return '';
if (!sectionEl) return 'Top Level';

var headerSpan = sectionEl.querySelector('.clims-vertical-nav-section-collapse__summary-action span[title]');
return headerSpan ? headerSpan.getAttribute('title').trim() : '';

3. Nav - Destination URL
Captures the link's href, falling back to the data-id attribute when href="#" (such as Wellness, Mental health, and Nutrition under Resources).

JavaScript
var path = (event && event.nativeEvent && event.nativeEvent.composedPath)
  ? event.nativeEvent.composedPath()
  : (event && event.composedPath ? event.composedPath() : []);

var linkEl = null;
var itemHost = null;

for (var i = 0; i < path.length; i++) {
  var el = path[i];
  if (!el || !el.matches) continue;
  if (!linkEl && el.matches('a.slds-nav-vertical__action')) {
    linkEl = el;
  }
  if (!itemHost && el.matches('c-mclaw-vertical-nav-item-lwc')) {
    itemHost = el;
    break;
  }
}

if (!linkEl) return '';
var href = linkEl.getAttribute('href') || '';
if (href && href !== '#' && href.indexOf('javascript:') !== 0) {
  return href;
}

var dataId = itemHost ? (itemHost.getAttribute('data-id') || '') : '';
return dataId.replace(/^thirdPartyLink_|^CommunityPageLink_/, '');

4. Nav - Action Type
Returns link_click for links, or evaluates aria-expanded on accordion buttons at click time to return expand or collapse.

JavaScript
var path = (event && event.nativeEvent && event.nativeEvent.composedPath)
  ? event.nativeEvent.composedPath()
  : (event && event.composedPath ? event.composedPath() : []);

for (var i = 0; i < path.length; i++) {
  var el = path[i];
  if (!el || !el.matches) continue;
  if (el.matches('a.slds-nav-vertical__action')) {
    return 'link_click';
  }
  if (el.matches('button.clims-vertical-nav-section-collapse__summary-action')) {
    var wasExpanded = el.getAttribute('aria-expanded') === 'true';
    return wasExpanded ? 'collapse' : 'expand';
  }
}
return '';

5. Page - Origin Page Name
Captures the page the user was viewing when they clicked the sidebar (required because s.tl() link beacons strip pageName in Adobe Analytics).

JavaScript
// Replace 'Page Name' with your existing Launch Page Name data element if you have one
var existingPageName = _satellite.getVar('Page Name');
if (existingPageName) return existingPageName;

var h1 = document.querySelector('#main h1');
var h1Text = h1 ? h1.textContent.trim() : '';
return h1Text || window.location.pathname;
Part 2: Create Rule 1 — Sidebar Navigation - Link Click
Go to Rules → Add Rule, name it Sidebar Navigation - Link Click, and configure the three sections:

Events (Click + under Events):

Extension: Core

Event Type: Click

Select Specific Elements → Elements matching the CSS selector:

CSS
#ims-navigation c-mclaw-left-nav-component-lwc a.slds-nav-vertical__action
Leave Delay link activation unchecked so Salesforce LWC single-page routing isn't interrupted.

Click Keep Changes.

Conditions (Click + under Conditions):

Logic Type: Regular

Extension: Core

Condition Type: Value Comparison

Left operand: %Nav - Clicked Item Text% | Operator: Does Not Equal | Right operand: (leave empty)

Click Keep Changes.

Actions (Add two actions in sequence):

Action 1 — Set Adobe Analytics Variables:

Extension: Adobe Analytics | Action Type: Set Variables

Under eVars / Props, map your data elements to your designated variable slots:

Origin Page eVar/prop ← %Page - Origin Page Name%

Parent Section eVar/prop ← %Nav - Parent Section%

Clicked Link eVar/prop ← %Nav - Clicked Item Text%

Destination URL eVar/prop ← %Nav - Destination URL%

Action Type eVar/prop ← %Nav - Action Type%

Under Events, select your existing Link Click event.

Click Keep Changes.

Action 2 — Send Beacon:

Extension: Adobe Analytics | Action Type: Send Beacon

Tracking: s.tl()

Link Type: Custom Link

Link Name: %Nav - Parent Section% | %Nav - Clicked Item Text%

Click Keep Changes, then Save the rule.

Part 3: Create Rule 2 — Sidebar Navigation - Accordion Toggle
Go to Rules → Add Rule, name it Sidebar Navigation - Accordion Toggle, and configure the three sections:

Events (Click + under Events):

Extension: Core

Event Type: Click

Select Specific Elements → Elements matching the CSS selector:

CSS
#ims-navigation c-mclaw-left-nav-component-lwc button.clims-vertical-nav-section-collapse__summary-action
Leave Delay link activation unchecked.

Click Keep Changes.

Conditions (Click + under Conditions):

Logic Type: Regular

Extension: Core

Condition Type: Value Comparison

Left operand: %Nav - Clicked Item Text% | Operator: Does Not Equal | Right operand: (leave empty)

Click Keep Changes.

Actions (Add two actions in sequence):

Action 1 — Set Adobe Analytics Variables:

Extension: Adobe Analytics | Action Type: Set Variables

Under eVars / Props, map:

Origin Page eVar/prop ← %Page - Origin Page Name%

Clicked Section eVar/prop ← %Nav - Clicked Item Text%

Action Type eVar/prop ← %Nav - Action Type%

Under Events, select your separate Accordion Expand/Collapse event.

Click Keep Changes.

Action 2 — Send Beacon:

Extension: Adobe Analytics | Action Type: Send Beacon

Tracking: s.tl()

Link Type: Custom Link

Link Name: Accordion | %Nav - Clicked Item Text% | %Nav - Action Type%

Click Keep Changes, then Save the rule.

Part 4: Build & Verify in Development
Navigate to Publishing Flow, select your Development library, click Add All Changed Resources, and click Save & Build for Development.

Open your site in Chrome, open DevTools Console, and run _satellite.setDebug(true).

Test all four interaction types while watching the Console and Network tab (filter by /b/ss/):

Top-level link (Make a claim): Confirm Sidebar Navigation - Link Click fires once with Parent Section = Top Level and your Link Click event.

Nested link (Claim history → Coverage and balances): Confirm the s.tl() hit fires before the URL updates, capturing Origin Page = Claim history, Parent Section = Benefits, and Destination URL = /s/benefits/coverage-and-balances.

Third-party href="#" link (Wellness): Confirm Destination URL resolves to [https://my.canadalife.com/Wellness_HealthConnected](https://my.canadalife.com/Wellness_HealthConnected) from data-id.

Accordion header (Resources + then -): Confirm Sidebar Navigation - Accordion Toggle fires with Action Type = expand on open and collapse on close, sending your Accordion event without triggering the Link Click event.

Once all four checks pass, submit the library to Staging and publish to Production.
