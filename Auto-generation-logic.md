New location for this page: [Auto generation logic](http://expedita.info/help/topic/xpd-autogen-logic)

One way that expeDITA services work to simplify user experience is to "do the right thing" with incomplete content structures. Many times, this approach actually feels intuitive and speeds up the workflow.

For example:

- If a map references a topic that does not yet exist, a stub topic will be generated. If the type attribute is set, the corresponding template will be used for that stub. The default is 'topic'.
- asdf

### Considerations

One possible design consideration is the possibility of importing a simple outline as a map. The item text becomes the navtitle and the slugified title becomes the filename. In the absence of other hints, the topic type defers to 'topic'. When this new map is displayed, it will undergo the standard "clone-as-needed' inspection and remediation. Voila! A ready-to-use map and its topics. 

- Issues: could this overwrite existing files of the same name?
- The DnD editor is generating wrong content into the href field. I suspect the browser sees an empty field as a continuation of that field, subsuming the message content that is in the next field. Simple fix might be to ensure that fields with no initial content (case of empty hrefs) get pre-populated by at least a dummy value. This is a possible solution to the "list-to-map" href-making issue, though.

### Related
When a topicref with a navtitle attribute value is displayed in the standard ToC-like view, the processor will display that value as a shortcut to otherwise using a file lookup to resolve that title. But if the navtitle attribute is missing, then of course the necessary lookup will be done.
