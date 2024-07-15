## Overriding Core Layouts

JoomCCK has some core layouts like:
- Alpha Index - located in <code>components/com_joomcck/layouts/core/markup/alphaIndex.php</code>
- On This Page - located in <code>components/com_joomcck/layouts/core/list/onThisPage.php</code>

If you want to override this layouts for a specific section simply create a new folder in <code>components/com_joomcck/layouts/apps/</code> and folder name will be section name in camel case format for example: <code>knowledge-base</code> will become <code>knowledgeBase</code>
<code>components/com_joomcck/layouts/apps/knowledgeBase/markup/alphaIndex.php</code>