One way that expeDITA services work to simplify user experience is to "do the right thing" with incomplete content structures. Many times, this approach actually feels intuitive and speeds up the workflow.

For example:

- If a map references a topic that does not yet exist, a stub topic will be generated. If the type attribute is set, the corresponding template will be used for that stub. The default is 'topic'.
- asdf

### Considerations

One possible design consideration is the possibility of importing a simple outline as a map. The item text becomes the navtitle and the slugified title becomes the filename. In the absence of other hints, the topic type defers to 'topic'. When this new map is displayed, it will undergo the standard "clone-as-needed' inspection and remediation. Voila! A ready-to-use map and its topics. 

- Issues: could this overwrite existing files of the same name?

### Related
When a topicref with a navtitle attribute value is displayed in the standard ToC-like view, the processor will display that value as a shortcut to otherwise using a file lookup to resolve that title. But if the navtitle attribute is missing, then of course the necessary lookup will be done.
