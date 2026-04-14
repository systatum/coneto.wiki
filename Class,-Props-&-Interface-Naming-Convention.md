## Core rule
When you have a component called `X`, its props interface is `XProps`.
Example: `NavTab` → `NavTabProps`. This keeps things simple, consistent,
and predictable across the codebase. No guesswork, no variation.

## Nested property types
If a property inside `XProps` needs its own custom type, name it
`ComponentName + FieldName`. Do not add `Props` unless the type is
actually meant to be passed as props to another component.

The intent here is clarity. A type should describe what it represents,
not how it is used somewhere else.

***Good example***
```ts
export interface NavTabProps {
  tabs?: NavTabTab[];        // describes a single tab
  actions?: NavTabAction[];  // describes a single action
  styles?: NavTabStyles;
}
```

***Bad example***
```ts
export interface NavTabProps {
  tabs?: NavTabTabProps[];   // unnecessary "Props"
  actions?: NavTabActionProps[];
}
```

The “Props” suffix implies something is being passed into a component.
Using it for plain data structures creates confusion and forces readers
to mentally resolve what the type actually represents.

Compare this:

```ts
export interface NavTabContentProps {
  actions?: SubMenuNavTab[]; // unclear meaning
  subItems?: NavTabSubItemsContentProps[]; // overly verbose
}
```

With this:

```ts
export interface NavTabContentProps {
  actions?: NavTabAction[];
  subItems?: NavTabSubItem[];
}
```

The second version is immediately readable. No translation step.

:warning: Exception: there are cases where strict application of the rule reduces clarity. If a field is explicitly another component’s props, keep its name:

```ts
export interface CardProps {
  icon?: FigureProps;           // data shape
  menuButton?: MenuButtonProps; // actual component props
}
```

If a field name ends with `on`, drop it in the type name:

```ts
export interface ButtonProps {
  showSubMenuOn?: ButtonShowSubMenuPosition;
}
```

The `on` suffix is part of the field semantics, not the type itself.

## Avoid wrapper types
Do not create a new type that simply renames an existing one.

***Bad example***
```ts
export type ButtonIcon = FigureProps;
export interface ButtonProps {
  icon?: ButtonIcon;
}
```

This adds indirection without meaning. The reader now has to resolve
ButtonIcon → FigureProps for no benefit.

***Better***
```ts
export interface ButtonProps {
  icon?: FigureProps;
}
```

Introduce a custom type only when it adds real semantic value.

## Styles and labels
Use plural forms: `XStyles` and `XLabels`.

These structures usually contain multiple fields, so plural naming
matches their actual shape.

Good: `NavTabStyles`, `ListLabels`, `DocumentViewerLabels`
Bad: `NavTabStyle`, `DocumentViewerLabel`

```ts
export interface DocumentViewerLabels {
  title?: string;
  downloadButton?: string;
  closeButton?: string;
  errorMessage?: string;
}

export interface DocumentViewerProps {
  labels?: DocumentViewerLabels;
  styles?: DocumentViewerStyles;
}
```

## Arrays
Do not encode plurality in the type name. Use `[]` for that.

```ts
export interface TipMenuProps {
  subMenuList?: TipMenuSubMenu[];
}
```

Same principle as `number[]`. The type stays singular; the container
expresses multiplicity.

## Type aliases, enums, and const objects
Name types as `ComponentName + FieldName`. Avoid `Type` or `Props`
suffixes.

Use full, readable keys in const objects. No abbreviations. This is to remove the need for documentation lookup.

***Bad example***
```ts
export const CardShadow = { Sm: "sm", Md: "md" }
```

***Good example***
```ts
export const CardShadow = { Small: "sm", Medium: "md" }
```

Consider making a type out of a const, like in this case, when appropriate:

```ts
export const TipMenuVariant = {
  Small: "sm",
  Medium: "md",
}

export type TipMenuVariant =
  (typeof TipMenuVariant)[keyof typeof TipMenuVariant]

export interface TipMenuProps {
  variant?: TipMenuVariant;
}
```

This pattern allows both readable access (`TipMenuVariant.Small`) and
direct usage (`"sm"`). The keys document intent; the type enforces it.

For numeric values, avoid const objects entirely:

***Bad example***
```ts
export const DocumentViewerInitialZoom = { 75: 75, 100: 100 }
```

This provides no ergonomic benefit and cannot be accessed cleanly.

***Good example***
```ts
export type DocumentViewerInitialZoom = 75 | 100
```

## When to bend the rules

These rules are defaults, not constraints. Minor inconsistencies will
exist. That is acceptable.

The goal is not rigid enforcement but maintaining a codebase where
types are immediately understandable. If a deviation improves clarity,
it is valid. If it introduces ambiguity, it is not.

Interesting discussion on these rules, and its exceptions, can be explored
in [this PR](https://github.com/systatum/coneto/pull/335).
