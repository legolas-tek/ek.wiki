The full formal grammar of the EK Programming Language can be found here. We use a flavour of BNF that is inspired by the one Swift uses.

## Definition

Nonterminal symbols are in italic, terminal ones are enclosed in double quotes or described in English in bold. We use an equals symbol for definitions.

A question mark (?) after a symbol means it is optional, an asterisk (*) means it is repeated 0 or more times, and a plus sign (+) means it is repeated 1 or more times.

Alternatives use pipes (|) and composition uses juxtaposition. Note that there is implicit _whitespace_ allowed in juxtaposition.

## Whitespace

_whitespace_ = _whitespace-item_+

_whitespace-item_ = _line-break_ | _space_ | _comment_

_line-break_ = **Line Feed (LF, U+000A)** | **Carriage Return (CR, U+000D)**

_space_ = **Any Unicode character in the Space general category**

_comment_ = "//" _comment-text_ _line-break_

_comment-text_ = **Any character except U+000A or U+000D** \*

## Identifiers

_identifier_ = _text-identifier_ | _identifier-operator_ | "[" | "]"

_text-identifier_ = _identifier-head_ _identifier-char_+

_identifier-head_ = **Any Unicode character in the UppercaseLetter, LowercaseLetter, TitlecaseLetter, ModifierLetter or OtherLetter unicode general category**

_identifier-char_ = _identifier-head_ | **Digits 0 through 9** | "'"

_identifier-operator_ = _identifier-operator-char_+

_identifier-operator-char_ = "/" | "-" | "+" | "*" | "!" | "?" | "%" | "<" | ">" | "&" | "|" | "^" | "~" | "=" | "." | "$"

## Literals

_literal_ = _float-literal_ | _int-literal_ | _string-literal_

_int-literal_ = _decimal-literal_

_decimal-literal_ = _decimal-digit_+

_decimal-digit_ = **Digits 0 through 9**

_float-literal_ = _decimal-digit_+ "." _decimal-digit_+

_quote_ = **The double quote character (")**

_string-literal_ = _quote_ _quoted-text_* _quote_

_quoted-text_ = _escape-sequence_ | **Any Unicode character except double quotes and backslash**

_escape-sequence_ = "\\" _escape-char_

_escape-char_ = "0" | "\\" | "t" | "n" | "r" | _quote_

## Definitions

_definition_ = _atom-definition_ | _type-definition_ | _struct-definition_ | _function-definition_ | _import-definition_

_atom-definition_ = "atom" _text-identifier_

_type-definition_ = "type" _text-identifier_ "=" _type_

_struct-definition_ = "struct" _text-identifier_ "{" _struct-elems_? "}"

_struct-elems_ = _struct-elem_ | _struct-elem_ "," _struct-elems_?

_struct-elem_ = _text-identifier_ _typed_

_import-definition_ = "import" _text-identifier_

## Functions

_function-definition_ = "fn" _function-pattern_ "=" _expression_ | "extern" "fn" _function-pattern_

_function-pattern_ = _function-pattern-item_+ _typed_? _precedence-clause_?

_function-pattern-item_ = _identifier_ | _placeholder_ | _argument-pattern_

_placeholder_ = "_"

_argument-pattern_ = "(" _argument_ ")"

_argument_ = "lazy"? _text-identifier_ _typed_?

_precedence-clause_ = "precedence" _precedence_

_precedence_ = _int-literal_

## Types

_typed_ = ":" _type_

_type_ = _paren-type_ | _text-identifier_ | _int-range_ | _union-type_ | _fn-type_

_paren-type_ = "(" type ")"

_union-type_ = _type_ "|" _type_

_fn-type_ = _type_ "->" _type_

_int-range_ = _int-literal_ | "[" _int-literal_? ".." _int-literal_? "]"

## Expressions

_expression_ = _primary-expr_ | _call_ | _struct-constructor_ | _lambda_ | _type-check_ | _arr-lit_

_struct-expr_ = _expression_ | _expression_ "," _struct-expr_

_struct-constructor_ = _text-identifier_ "{" _struct-expr_? "}"

_primary-expr_ = _paren-expr_ | _literal_

_paren-expr_ = "(" _expression_ ")"

_arr-lit_ = "[" _struct-expr_? "]"

_call_ = _call-item_+

_call-item_ = _identifier_ | _expression_ | _placeholder_

_lambda_ = "\" _lambda-args_ "=" _expression_

_lambda-args_ = _identifier_+

_type-check_ = _expression_ "is" _type_