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

No admin upload UI is needed — Joomla's built-in Media Manager (or any FTP client) can place the PNGs.