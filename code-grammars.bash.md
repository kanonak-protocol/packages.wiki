*Code Grammar*

# Bash

[Code Grammar](code-grammars.~CodeGrammar)

- **Language:** bash
- **Rule:**
  - **Token Class:** [Comment](code-grammars.comments)
  - **Pattern:** \#.\*
  - **Token Class:** [String](code-grammars.string)
  - **Pattern:** "(?:\[^"\\\\\]\|\\\\.)\*"
  - **Token Class:** [String](code-grammars.string)
  - **Pattern:** '\[^'\]\*'
  - **Token Class:** [Flag](code-grammars.flag)
  - **Pattern:** \\s--?\[A-Za-z\]\[\\w-\]\*
  - **Token Class:** [Operator](code-grammars.operator)
  - **Pattern:** \[\|&;\>\<\]

---

*Generated from kanonak.org/code-grammars@1.2.0/bash. Edit the package, not this page.*
