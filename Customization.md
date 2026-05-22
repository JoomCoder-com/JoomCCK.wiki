## Overriding Core Layouts

JoomCCK has some core layouts like:
- Alpha Index - located in <code>components/com_joomcck/layouts/core/markup/alphaIndex.php</code>
- On This Page - located in <code>components/com_joomcck/layouts/core/list/onThisPage.php</code>

If you want to override this layouts for a specific section follow this steps:
- Create a new folder in <code>components/com_joomcck/layouts/apps/</code>
- Folder name will be section alias in camel case format for example: <code>knowledge-base</code> will become <code>knowledgeBase</code>

Here examples

<code>components/com_joomcck/layouts/apps/knowledgeBase/markup/alphaIndex.php</code>
<code>components/com_joomcck/layouts/apps/knowledgeBase/list/onThisPage.php</code>

## Customizing Record Buttons (bookmark, follow, repost, compare, print)

Each of the record-action buttons renders from its own layout file, so you can restructure a single button's HTML without touching the rest:

- <code>components/com_joomcck/layouts/core/list/recordParts/buttonBookmark.php</code>
- <code>components/com_joomcck/layouts/core/list/recordParts/buttonFollow.php</code>
- <code>components/com_joomcck/layouts/core/list/recordParts/buttonRepost.php</code>
- <code>components/com_joomcck/layouts/core/list/recordParts/buttonCompare.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/buttonBookmark.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/buttonFollow.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/buttonRepost.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/buttonPrint.php</code>

The parent <code>buttonsManage.php</code> in each folder is now a thin composition shell that just calls each of the four (list) or five (single) button layouts in order.

### Using a button layout on its own

Render any button directly from any template — no need to drop the whole <code>buttonsManage.php</code> btn-group. Example inside a custom list template:

```php
<?php echo \Joomcck\Layout\Helpers\Layout::render(
    'core.list.recordParts.buttonBookmark',
    ['record' => $item, 'type' => $submissionTypes[$item->type_id], 'params' => $params]
); ?>
```

Data keys expected by each layout:

| Layout | Required keys |
| --- | --- |
| <code>buttonBookmark</code> | <code>record</code>, <code>type</code>, <code>params</code> |
| <code>buttonFollow</code> | <code>record</code>, <code>section</code>, <code>params</code> (optional) |
| <code>buttonRepost</code> | <code>record</code>, <code>section</code> |
| <code>buttonCompare</code> | <code>record</code>, <code>type</code>, <code>section</code> |
| <code>buttonPrint</code> | <code>record</code>, <code>params</code> (optional) |

Each layout emits nothing if the viewer lacks permission or the record doesn't qualify — same gating that <code>HTMLFormatHelper::bookmark()</code> / <code>follow()</code> / <code>repost()</code> / <code>compare()</code> apply. Those helper methods still exist and now delegate to these layouts, so any existing caller keeps working.

### Overriding a single button's HTML

To change the markup of just one button site-wide, drop an override file in your active Joomla template:

<code>templates/&lt;your-template&gt;/html/layouts/core/list/recordParts/buttonBookmark.php</code>

Section-specific override (same rules as other core layouts):

<code>components/com_joomcck/layouts/apps/&lt;sectionName&gt;/list/recordParts/buttonBookmark.php</code>

## Custom icon packs for bookmark and follow buttons

Both buttons use folderlist parameters that auto-discover icon packs from the <code>media/com_joomcck/icons/</code> tree. Add new packs without touching any code.

**Bookmark icons** — folder convention <code>media/com_joomcck/icons/bookmarks/&lt;packName&gt;/state0.png</code> and <code>state1.png</code>. Ships with <code>star</code> (default), <code>bookmark</code>, and <code>tick</code>.

**Follow icons** — folder convention <code>media/com_joomcck/icons/follow/&lt;packName&gt;/state0.png</code> and <code>state1.png</code>. Ships with <code>default</code>.

To add your own pack:

1. Create a new folder, e.g. <code>media/com_joomcck/icons/follow/hearts/</code>.
2. Drop two PNGs inside: <code>state0.png</code> (not followed / not bookmarked) and <code>state1.png</code> (active).
3. In Joomla admin, open the section's template settings and pick your pack from the "Bookmark icons" or "Follow button icons" dropdown — the folderlist field discovers it automatically.

You can also place the PNGs with Joomla's built-in Media Manager (or any FTP client) — no upload step required.

### Uploading a pack from the template settings

The "Bookmark icons" and "Follow button icons" selectors now include an inline **upload** widget (an
<code>mjiconpack</code> form field). Enter a pack name, choose a <code>.zip</code> of images, and click
Upload — the pack is extracted to <code>media/com_joomcck/icons/&lt;bookmarks|follow&gt;/&lt;packName&gt;/</code>
and immediately selected in the dropdown, no page reload.

For bookmark/follow packs the archive must contain <code>state0</code> and <code>state1</code> images
(any of png/gif/jpg/jpeg/webp/svg). The endpoint is locked down: it requires com_joomcck manage rights
and a valid CSRF token, confines writes to <code>media/com_joomcck/icons/</code>, flattens every archive
entry to its basename (so a crafted path can never escape the target), accepts only image extensions, and
caps the upload size and file count.

## Raw button values for fully custom markup

When overriding a button layout is more than you need, ask <code>HTMLFormatHelper</code> for the raw
values and build your own HTML. Each accessor returns an array of primitives, or <code>null</code> when
the current user/record isn't eligible (same gating the default buttons apply):

| Method | Returns (keys) |
| --- | --- |
| <code>HTMLFormatHelper::bookmarkData($record, $type, $params)</code> | state, pack, icon, alt, tip, id, onclick, sectionId |
| <code>HTMLFormatHelper::followData($record, $section, $params)</code> | state, pack, icon, alt, tip, id, onclick, sectionId |
| <code>HTMLFormatHelper::repostData($record, $section)</code> | icon, alt, tip, id, onclick, sectionId |
| <code>HTMLFormatHelper::compareData($record, $type, $section)</code> | icon, alt, tip, id, hidden, onclick, sectionId |
| <code>HTMLFormatHelper::printData($record, $params)</code> | url, tip, onclick |
| <code>HTMLFormatHelper::editData($record, $type, $section)</code> | href, label, icon |

Example — a custom bookmark control with no wrapper button:

```php
<?php if ($d = HTMLFormatHelper::bookmarkData($item, $submissionTypes[$item->type_id], $params)): ?>
    <a href="#" class="my-bookmark" onclick="<?php echo $d['onclick']; ?>">
        <img src="<?php echo $d['icon']; ?>" alt="<?php echo $d['alt']; ?>">
    </a>
<?php endif; ?>
```

The default per-button layouts are themselves thin wrappers over these accessors, so the values you get
are exactly what the stock buttons use.

## Customizing the settings (controls) dropdown

The settings/controls dropdown is now its own layout, separate from the button group:

- <code>components/com_joomcck/layouts/core/list/recordParts/controlsMenu.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/controlsMenu.php</code>

Override either in your template — <code>templates/&lt;your-template&gt;/html/layouts/core/list/recordParts/controlsMenu.php</code>
— to restructure the menu without touching the surrounding buttons. The layout receives
<code>$controls</code> (the per-record control array) and <code>$record</code> (the full item). The
Modern UI uses Tailwind variants under <code>layouts/modern/...</code> which the
<code>core.*</code>→<code>modern.*</code> resolver picks automatically.

## Standalone edit button

The edit action is available on its own, independent of the dropdown:

- <code>components/com_joomcck/layouts/core/list/recordParts/buttonEdit.php</code>
- <code>components/com_joomcck/layouts/core/single/recordParts/buttonEdit.php</code>

Turn it on in the template settings with the **Edit button** option (<code>item_edit_button</code>) to show
it inline next to the other record actions, or render it anywhere yourself:

```php
<?php echo \Joomcck\Layout\Helpers\Layout::render(
    'core.list.recordParts.buttonEdit',
    ['record' => $item, 'type' => $submissionTypes[$item->type_id], 'section' => $this->section]
); ?>
```

It emits nothing for visitors who lack edit rights (<code>MECAccess::allowEdit</code>).

## Filter (funnel) icons

The inline author/type "funnel" filter links render through a single overridable layout,
<code>components/com_joomcck/layouts/core/list/recordParts/recordFilter.php</code>, and their icon is
chosen per template via the **Author filter icon** (<code>item_author_filter_icon</code>) and **Type
filter icon** (<code>item_type_filter_icon</code>) parameters. Override the layout to change the funnel
structure everywhere at once; change the parameter to swap just the icon.