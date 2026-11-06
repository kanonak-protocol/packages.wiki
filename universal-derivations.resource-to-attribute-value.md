*Instance Transformation*

# resource-to-attribute-value

[Instance Transformation](transformations.~InstanceTransformation)

- **Input Pattern:**
  - **Matches Class:** [Resource](core-rdf.~Resource)
- **Artifact Name:**
  - **URI Name Of:**
    - **Var Name:** input
- **Outputs:** [DynamoDB JSON](transformations.dynamodb-json)
- **Rule:**
  - **AST Class:** [Document](document-ast.~Document)
  - **Set:**
    - **Field:** [Metadata](document-ast.metadata)
    - **Bind Value:**
      - **AST Class:** [Structured Map](document-ast.~StructuredMap)
      - **Set:**
        - **Field:** [Entries](document-ast.entries)
        - **Bind Value:**
          - **Source:**
            - **Statements Of:**
              - **Var Name:** input
          - **Loop Var:** stmt
          - **Emit:**
            - **AST Class:** [Structured Entry](document-ast.~StructuredEntry)
            - **Set:**
              - **Field:** [Key](document-ast.key)
              - **Bind Value:**
                - **URI Name Of:**
                  - **Predicate Of:**
                    - **Var Name:** stmt
              - **Field:** [Value](document-ast.value)
              - **Bind Value:**
                - **Let Name:** currentValue
                - **Let Value:**
                  - **Statement Source:**
                    - **Var Name:** stmt
                - **Let Body:**
                  - **Fragment Ref:** [as-attribute-value](universal-derivations.as-attribute-value)

---

*Generated from kanonak.org/universal-derivations@1.11.0/resource-to-attribute-value. Edit the package, not this page.*
