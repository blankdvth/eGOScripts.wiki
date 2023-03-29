*Canned Responses are used in post boxes on all threads, to allow you to automatically fill in various saved content.*

---

# Adding Canned Responses

This guide will detail how to add your own canned responses through the Forum Enhancement Script.

All canned responses use the following format in the config:

```
===
- Name
- Category
Content
===
```

Name is the name of the canned response that will be shown in the interface. Category is the name of the dropdown the canned response will be filed under (alongside all other responses with the same category). Finally, content is where your actual content will be.

Categories will be shown left to right in the order they are configured, as well as individual canned responses, which show top to bottom in their respective categories in the order they are configured.

`===` is used as a separator for configs, they are needed at the very bottom of configs, however only needs to be put at the top once (for the first config), otherwise they can be omitted. Ensure that `===` is not used in your content at the start of a line (it is okay to put this in the middle, or after a space at the start of the line).

For example, if I wanted to have two templates to greet people:
```
===
- Say Hello
- Greetings
Hello there!
===
- Say Good Morning
- Greetings
Good morning!
===
```

(note: having two separators on separate lines in the middle is accepted as well)

## Placeholders
SoonTM