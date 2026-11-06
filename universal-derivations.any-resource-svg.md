*Instance Transformation*

# any-resource-svg

[Instance Transformation](transformations.~InstanceTransformation)

- **Input Pattern:**
  - **Matches Class:** [Resource](core-rdf.~Resource)
- **Artifact Name:**
  - **URI Name Of:**
    - **Var Name:** input
- **Outputs:** [SVG](transformations.svg)
- **Rule:**
  - **AST Class:** [Document](document-ast.~Document)
  - **Set:**
    - **Field:** [Children](document-ast.children)
    - **Bind Value:**
      - **Parts:**
        - **AST Class:** [Raw Block](document-ast.~RawBlock)
        - **Set:**
          - **Field:** [Media Type](document-ast.mediaType)
          - **Bind Value:**
            - **Ref To:** [SVG](document-ast.image-svg-xml)
          - **Field:** [Raw Content](document-ast.rawContent)
          - **Bind Value:**
            - **Parts:**
              - **String Literal Value:** \<svg xmlns="http://www.w3.org/2000/svg" width="500" height="auto" viewBox="0 0 500 600" preserveAspectRatio="xMinYMin meet"\> \<rect width="500" height="600" fill="white" stroke="\#d0d7de" stroke-width="1" rx="6"/\> \<text x="20" y="36" font-family="-apple-system, Segoe UI, Helvetica, Arial, sans-serif" fill="\#1f2328"\>
              - **String Literal Value:** \<tspan font-size="20" font-weight="600"\>
              - **Primary:**
                - **Read Source:**
                  - **Var Name:** input
                - **Read Property:** [Label](core-rdf.label)
              - **Alternate:**
                - **URI Name Of:**
                  - **Var Name:** input
              - **String Literal Value:** \</tspan\>
              - **String Literal Value:** \<tspan x="20" dy="22" font-size="11" fill="\#6e7781" font-family="ui-monospace, SFMono-Regular, Menlo, monospace"\>
              - **Subject Of:**
                - **Var Name:** input
              - **String Literal Value:** \</tspan\>
              - **String Literal Value:** \<tspan x="20" dy="28" font-size="11" fill="\#8b949e" font-weight="600" letter-spacing="0.06em"\>PROPERTIES\</tspan\>
              - **Source:**
                - **Statements Of:**
                  - **Var Name:** input
              - **Loop Var:** stmt
              - **Emit:**
                - **Parts:**
                  - **String Literal Value:** \<tspan x="20" dy="20" font-size="13" fill="\#1f2328"\>
                  - **URI Name Of:**
                    - **Predicate Of:**
                      - **Var Name:** stmt
                  - **String Literal Value:** \</tspan\>
              - **String Literal Value:** \</text\>\</svg\>

---

*Generated from kanonak.org/universal-derivations@1.11.0/any-resource-svg. Edit the package, not this page.*
