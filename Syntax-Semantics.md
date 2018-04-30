A collection of semantic rules which check validity of well-formed Fluent resources. The rules are defined using a CSS-like selector syntax. _This is a draft. The rules don't match the Syntax 0.6 AST._

## Placeables

Well-formed Placeables:

    Placeable >
        expression > Expression

Invalid Placeables:

    Placeable >
        expression > AttributeExpression >
            ref > MessageReference

## Selectors

Well-formed Selectors:

    SelectExpression >
        selector > Expression:not(SelectExpression)

Invalid Selectors:

    SelectExpression >
        selector > VariantExpression >
            ref > TermReference