*Escape Hint*

# DynamoDB Number

Emit as a DynamoDB \`N\` attribute value. The hinted value must be a StringScalar holding a numeric literal; the backend emits \`{ "N": "\<value\>" }\` (DynamoDB carries numbers as strings). Use this for decimals and other numbers a transformation produces as a string. An IntegerScalar already serializes as \`N\` and needs no hint.

[Escape Hint](document-ast.~EscapeHint)

<!-- LookRenderer.Details: no properties -->

---

*Generated from kanonak.org/document-ast@1.5.0/esc-dynamodb-number. Edit the package, not this page.*
