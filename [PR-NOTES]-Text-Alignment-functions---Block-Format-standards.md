Commit: [link](https://github.com/aldycool/flutter-quill/commit/e58d1b4824fd20aff6ba6aa1fb9ccdb7c26f74c5)

This PR involves the following changes

- Finalized Text Alignment functionalities including its behavior, its effect against other block formats, and its toolbar buttons.
- Quill JS Block Formats standards including their exclusivity and inclusivity behaviors as  discussed in this [discussion](https://github.com/singerdmx/flutter-quill/discussions/375).

Listed below are notable changes with their locations. I'll try to be as brief as possible while still explains clearly of what they are trying to do.

#### Enforce Block Format exclusivity by rule

Change locations:

- lib/src/models/rules/format.dart:42
- lib/src/models/rules/format.dart:73

Since the `ResolveLineFormatRule` class rule is to resolve the line format, then I think the block format exclusivity should also be handled and enforced here. The `removedBlocks` variable will contain unsets (value = null) for any existing operation exclusive attributes, therefore it will act like a "toggle" to turn off existing exclusive format and turn on the new
exclusive format.

#### `Block` style now can contain multiple attributes

Change locations:

- lib/src/models/documents/nodes/line.dart:215

The current implementation of applying block styles (prior this PR change) is actually "replacing" an existing block styles (`parentStyle`) with `newStyle` which has a side effect. For example, for a sample text that contains nested list like this:

```
1. This is a text
   a. This is a sub text
```

Its Delta representation in `flutter-quill` is already correct, which is like this:

```json
[
  {"insert": "This is a text"},
  {"insert": "\n", "attributes": {"list": "ordered"}},
  {"insert": "This is a sub text"},
  {"insert":"\n", "attributes": {"list": "ordered", "indent": 1}}
]
```

But, the constructed `Block` instances styles in the `Document` is like the following (these are their `toString()` results):

```
// This is the `Block` for the first text:
Block (§ {{list: Attribute{key: list, scope: AttributeScope.BLOCK, value: ordered}}}
  └ ¶ Instance of 'Text' ⏎ {Attribute{key: list, scope: AttributeScope.BLOCK, value: ordered}})

// This is the `Block` for the second text:
Block (§ {{indent: Attribute{key: indent, scope: AttributeScope.BLOCK, value: 1}}}
  └ ¶ Instance of 'Text' ⏎ {Attribute{key: list, scope: AttributeScope.BLOCK, value: ordered}, Attribute{key: indent, scope: AttributeScope.BLOCK, value: 1}})
```

Notice that the second text's `Block` style is only have `indent` and without `list`, which makes it difficult to detect its continuation with the previous parent indent, and also this block style is kind of ambiguous (is it only a standard indented text
without list? or inside a list?). At the moment of writing, this information is needed in the `EditableTextBlock._getIndentWidth()` to produce the correct indent value. So here we attempt to merge the existing `Block` style (which has `list`) with the newly applied block style (which has `indent`). While doing this, we try to respect the block style exclusivity rules too (from `Attribute.exclusiveBlockKeys`). **IMPORTANT NOTE**: this change allows the `Block`'s style to contain more than one Quill Block Formats, but still respect the exclusivity. For example, now it can contains variety of Block Formats like these:

- One exclusive: `{ "header": 1 }`
- One exclusive + one inclusive: `{ "list": "ordered", "align": "center" }`
- One exclusive + two inclusives: `{ "code-block": true, "indent": 1, "align": "center" }`

Any exclusive style shall be guaranteed to exist only as one style among several inclusive styles. The "dangerous" part for now is, the `Style.getBlockExceptHeader()` method now becomes ambiguous as this method only returns one block style. So now we have to be careful for its usage. I've checked the `getBlockExceptHeader()` references and it has been used in several places. For most usages, it's only used for flow control only (only checks for its presence), except the one in the `TextLine._getLineStyle()` where it is used as a base style for the line. Read the modification in the `_getLineStyle()` for details.

#### More specific conditionals to handle different formats

Change locations:

- lib/src/widgets/text_block.dart:216
  Not all Block elements should have extra indents (as demonstrated on Windows WordPad and MacOS TextEdit). The following lists all possible block attributes with their effects:
  - IndentAttribute: already handled on the original code (adds multiplied indentation value)
  - BlockQuoteAttribute: already handled on the original code (adds 16.0)
  -   ListAttribute: preserve original code intention (adds 32.0)
  - CodeBlockAttribute: preserve original code intention (adds 32.0)
  - HeaderAttribute: should not add indentation
  - AlignAttribute: should not add indentation

- lib/src/widgets/text_line.dart:107
  Adapt to more generic alignments to prepare RTL support if needed later.

- lib/src/widgets/text_line.dart:143
  The `block` style has been modified to return only one exclusive style, and at this point, it can only be either `blockQuote`, `codeBlock`, or `list` (as `header` is already processed earlier). The rest inclusive block styles such as `indent`, `align`, and `direction` should not affect the text style whatsoever, as by design, those inclusive styles are only affecting layouts, not text styles.

- lib/src/widgets/raw_editor.dart:316
- lib/src/widgets/simple_viewer.dart:298
- lib/src/widgets/text_line.dart:156
  Added more specific conditions to not always defaulted to `lists` style.

#### Toolbar button for Text Alignment

Change locations:

- lib/src/widgets/toolbar.dart:(various line numbers)
  Added alignment buttons in toolbar.

#### Remove some existing Toolbar behaviors in regards of the new Block Format Exclusivity rule

Change locations:

- lib/src/widgets/toolbar/toggle_check_list_button.dart:84
- lib/src/widgets/toolbar/toggle_style_list_button.dart:59

I've removed the `isInCodeBlock` checking here. I know that this is required to disable other toolbar buttons while in CodeBlock mode. But, since the block format exclusivity is now centrally handled in `ResolveLineFormatRule` class, I feel that handling at the toolbar level is not necessary anymore (CMIIW).

#### Additional Notes For Improvement Later

One last note, after learning much of the code base, I think the implementation of `Block` class to handle the block visual rendering, such as lists numbers / code blocks / block quotes / etc (probably includes the image and video), feels rather "hacky". I don't know if you've considered of trying to implement the rendering those block formats in pure `RichText` inline spans? because the spans can support `WidgetSpan`, we could convert those block formats to real widgets (probably needs to dive down into `RenderObject` a little bit, depends on the situation) and let Flutter handle the rendering. This way, combined block formats (for example, a block quote complete with its decoration, combined with centered alignment or RTL direction) can be combined safely without dependencies on different parts of the code base, and correctly rendered without (I think) much effort, CMIIW. But this will be such a Huge Task to complete, so... let's see :D.
