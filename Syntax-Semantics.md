A collection of semantic rules which check validity of well-formed Fluent resources. The rules are defined using a CSS-like selector syntax.

_This is a draft._

## Patterns

Well-formed Patterns:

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

Invalid VariantLists:

    Message.value VariantList
    SelectExpression.variants > Variant.value > VariantList

## Placeables

Well-formed Placeables:

    Placeable.expression > Expression

Invalid Placeables:

    Placeable.expression > AttributeExpression.ref > TermReference

## Select Expressions

Well-formed Select Expressions:

    SelectExpression.selector > Expression:not(SelectExpression)

Invalid Select Expressions:

    SelectExpression.selector > MessageReference
    SelectExpression.selector > TermReference
    SelectExpression.selector > VariantExpression
    SelectExpression.selector > AttributeExpression.ref > MessageReference