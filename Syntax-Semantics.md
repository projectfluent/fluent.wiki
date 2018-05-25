A collection of semantic rules which check validity of well-formed Fluent resources. The rules are defined using a CSS-like selector syntax.

_This is a draft._

## Patterns

Well-formed Patterns:

    Message.value > Pattern
    Term.value > Pattern
    Attribute.value > Pattern
    Variant.value > Pattern

Valid Patterns:

    Message.value > Pattern
    Term.value > Pattern
    Attribute.value > Pattern
    Variant.value > Pattern

## VariantLists

Well-formed VariantLists:

    Message.value > VariantList
    Term.value > VariantList
    Attribute.value > VariantList
    Variant.value > VariantList

Valid VariantLists:

    Term.value > VariantList
    Term.attributes > Attribute.value > VariantList
    VariantList.variants > Variant.value > VariantList

Invalid VariantLists:

    Message.value VariantList
    SelectExpression.variants > Variant.value > VariantList

## Placeables

Well-formed Placeables:

    Placeable.expression > Expression

Valid Placeables:

    Placeable.expression > StringExpression
    Placeable.expression > NumberExpression
    Placeable.expression > MessageReference
    Placeable.expression > TermReference
    Placeable.expression > VariableReference
    Placeable.expression > VariantExpression
    Placeable.expression > AttributeExpression.ref > MessageReference
    Placeable.expression > AttributeExpression.ref > VariableReference
    Placeable.expression > CallExpression
    Placeable.expression > SelectExpression

Invalid Placeables:

    Placeable.expression > AttributeExpression.ref > TermReference

## Select Expressions

Well-formed Select Expressions:

    SelectExpression.selector > Expression:not(SelectExpression)

Valid Select Expressions:

    SelectExpression.selector > StringExpression
    SelectExpression.selector > NumberExpression
    SelectExpression.selector > VariableReference
    SelectExpression.selector > AttributeExpression.ref > TermReference
    SelectExpression.selector > CallExpression

Invalid Select Expressions:

    SelectExpression.selector > MessageReference
    SelectExpression.selector > TermReference
    SelectExpression.selector > VariantExpression
    SelectExpression.selector > AttributeExpression.ref > MessageReference