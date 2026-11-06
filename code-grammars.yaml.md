*Code Grammar*

# YAML

[Code Grammar](code-grammars.~CodeGrammar)

- **Language:** yaml
- **Rule:**
  - **Token Class:** [Comment](code-grammars.comments)
  - **Pattern:** \#.\*
  - **Token Class:** [String](code-grammars.string)
  - **Pattern:** "(?:\[^"\\\\\]\|\\\\.)\*"
  - **Token Class:** [String](code-grammars.string)
  - **Pattern:** '\[^'\]\*'
  - **Token Class:** [Key](code-grammars.key)
  - **Pattern:** \[A-Za-z\_\]\[\\w.-\]\*(?=\\s\*:)
  - **Token Class:** [Boolean](code-grammars.boolean)
  - **Pattern:** \\b(?:true\|false\|null\|yes\|no)\\b
  - **Token Class:** [Number](code-grammars.number)
  - **Pattern:** \\b\\d+(?:\\.\\d+)\*\\b
  - **Token Class:** [Punctuation](code-grammars.punctuation)
  - **Pattern:** \[:\\\[\\\]{},-\]

---

*Generated from kanonak.org/code-grammars@1.2.0/yaml. Edit the package, not this page.*
