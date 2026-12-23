*Expression Fragment*

# as-attribute-value

[Expression Fragment](transformations.~ExpressionFragment)

- **Body:**
  - **Condition:**
    - **Kind Check:**
      - **Var Name:** currentValue
  - **Then Build:**
    - **AST Class:** [Structured List](document-ast.~StructuredList)
    - **Set:**
      - **Field:** [Items](document-ast.items)
      - **Bind Value:**
        - **Source:**
          - **Var Name:** currentValue
        - **Loop Var:** item
        - **Map Body:**
          - **Let Name:** currentValue
          - **Let Value:**
            - **Var Name:** item
          - **Let Body:**
            - **Fragment Ref:** [as-attribute-value](universal-derivations.as-attribute-value)
  - **Else Build:**
    - **Condition:**
      - **Kind Check:**
        - **Var Name:** currentValue
    - **Then Build:**
      - **AST Class:** [Structured Map](document-ast.~StructuredMap)
      - **Set:**
        - **Field:** [Entries](document-ast.entries)
        - **Bind Value:**
          - **Source:**
            - **Statements Of:**
              - **Var Name:** currentValue
          - **Loop Var:** subStmt
          - **Emit:**
            - **AST Class:** [Structured Entry](document-ast.~StructuredEntry)
            - **Set:**
              - **Field:** [Key](document-ast.key)
              - **Bind Value:**
                - **URI Name Of:**
                  - **Predicate Of:**
                    - **Var Name:** subStmt
              - **Field:** [Value](document-ast.value)
              - **Bind Value:**
                - **Let Name:** currentValue
                - **Let Value:**
                  - **Statement Source:**
                    - **Var Name:** subStmt
                - **Let Body:**
                  - **Fragment Ref:** [as-attribute-value](universal-derivations.as-attribute-value)
    - **Else Build:**
      - **Condition:**
        - **Kind Check:**
          - **Var Name:** currentValue
      - **Then Build:**
        - **AST Class:** [String Scalar](document-ast.~StringScalar)
        - **Set:**
          - **Field:** [String Value](document-ast.stringValue)
          - **Bind Value:**
            - **Subject Of:**
              - **Var Name:** currentValue
      - **Else Build:**
        - **Condition:**
          - **Kind Check:**
            - **Var Name:** currentValue
        - **Then Build:**
          - **AST Class:** [String Scalar](document-ast.~StringScalar)
          - **Set:**
            - **Field:** [String Value](document-ast.stringValue)
            - **Bind Value:**
              - **Parts:**
                - **Var Name:** currentValue
            - **Field:** [Escape Hint](document-ast.escapeHint)
            - **Bind Value:**
              - **Ref To:** [DynamoDB Boolean](document-ast.esc-dynamodb-bool)
        - **Else Build:**
          - **Condition:**
            - **Kind Check:**
              - **Var Name:** currentValue
          - **Then Build:**
            - **AST Class:** [Integer Scalar](document-ast.~IntegerScalar)
            - **Set:**
              - **Field:** [Integer Value](document-ast.integerValue)
              - **Bind Value:**
                - **Var Name:** currentValue
          - **Else Build:**
            - **AST Class:** [String Scalar](document-ast.~StringScalar)
            - **Set:**
              - **Field:** [String Value](document-ast.stringValue)
              - **Bind Value:**
                - **Parts:**
                  - **Var Name:** currentValue

## Referenced by

### ← Fragment Ref

- [resource-to-attribute-value](universal-derivations.resource-to-attribute-value)

---

*Generated from kanonak.org/universal-derivations@1.12.0/as-attribute-value. Edit the package, not this page.*
