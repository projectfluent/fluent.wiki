A collection of semantic rules which check validity of well-formed Fluent resources. The rules are defined using a CSS-like selector syntax.

_This is a draft. The rules don't match the Syntax 0.6 AST._ 

## Placeables

Well-formed Placeables:

    Placeable > expression > Expression

Valid Placeables:

    Placeable > expression > StringExpression
    Placeable > expression > NumberExpression
    Placeable > expression > MessageReference
    Placeable > expression > TermReference
    Placeable > expression > VariableReference
    Placeable > expression > VariantExpression
    Placeable > expression > AttributeExpression > ref > MessageReference
    Placeable > expression > AttributeExpression > ref > VariableReference
    Placeable > expression > CallExpression
    Placeable > expression > SelectExpression

Invalid Placeables:

    Placeable > expression > AttributeExpression > ref > TermReference

## Select Expressions

Well-formed Select Expressions:

    SelectExpression > selector > Expression:not(SelectExpression)

Valid Select Expressions:

    SelectExpression > selector > StringExpression
    SelectExpression > selector > NumberExpression
    SelectExpression > selector > VariableReference
    SelectExpression > selector > AttributeExpression > ref > VariableReference
    SelectExpression > selector > CallExpression

Invalid Select Expressions:

    SelectExpression > selector > MessageReference
    SelectExpression > selector > TermReference
    SelectExpression > selector > VariantExpression
    SelectExpression > selector > AttributeExpression > ref > MessageReference