This standardization keeps things simple, consistent,
and predictable across the codebase. No guesswork, no variation.

## Component props

When you have a component called `X`, its props interface is `XProps`.
Example: `NavTab` → `NavTabProps`. The “Props” suffix implies something
is being passed into a component. Using it for plain data structures
creates confusion and forces readers to mentally resolve what the
type actually represents.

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

The second version is immediately readable, and standardized, right?
We will discuss the rules further.

## Field naming

If a field (or property) inside `XProps` needs its own custom type, name it
`ComponentName + FieldName`, do not add `Props` unless the type is
actually meant to be passed as props to another component.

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

**Exceptions**: there are cases where strict application of the rule reduces clarity:

1. Avoid re-wrapping `FigureProps`. Re-wrapping here means creating a new type that simply renames an existing one.

    ***Bad example***
    ```ts
    export type ButtonIcon = FigureProps;
    export interface ButtonProps {
      icon?: ButtonIcon;
    }
    ```

    ***Better***

    ```ts
    export interface ButtonProps {
      icon?: FigureProps;
    }
    ```

1. If a field name ends with `on`, drop it in the type name and use
  `Position` instead:

    ```ts
    export interface ButtonProps {
      showSubMenuOn?: ButtonShowSubMenuPosition;
    }
    ```

    The `on` suffix is part of the field semantics, not the type itself.

## Functions

For a function, the pattern is: `XArgs`, so if we need to type the args
of a function called `onComplete`, the name of such type should be
`OnCompleteFunctionArgs`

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

## Constant objects

Use full, readable keys in const objects. No abbreviations. This is to remove the need for documentation lookup.

***Bad example***

```ts
export const CardShadow = { Sm: "sm", Md: "md" }
```

***Good example***

```ts
export const CardShadow = { Small: "sm", Medium: "md" }
```

Keep key and value aligned, as much as possible. This is a bad
example:

```ts
export const FormFieldRowJustifyPosition = {
  Center: "center",
  Start: "flex-start", // BAD: key-value mismatch
  End: "flex-end", // BAD: key-value mismatch
  Between: "space-between", // BAD: key-value mismatch 
};
```

Better:

```ts
export const FormFieldRowJustifyPosition = {
  Center: "center",
  Start: "start",
  End: "end",
  SpaceBetween: "space-between",
} as const;
```

Consider making a type out of a const, such that the keys document intent
and the type enforces it, like in this case:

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
direct usage (`"sm"`).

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
in [this PR](https://github.com/systatum/coneto/pull/335), [here](https://github.com/systatum/coneto/pull/355#discussion_r3098646183).