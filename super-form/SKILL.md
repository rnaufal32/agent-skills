---
name: super-form
description: Use this skill whenever the user is writing Flutter/Dart code that uses the Super Form package (super_form) for form state management — creating SuperForm widgets, form fields (TextSuperFormField and similar), validation rules (RequiredRule, MinimumLengthRule, CustomRule, IsEqualRule, etc.), dynamic or virtual fields, validation modes, error display (SuperFormErrorText), initial values, or state restoration. Trigger this any time super_form, SuperForm, TextSuperFormField, SuperFormField, SuperFormFieldRule, or "Super Form" (the Flutter package, not generic "super form" phrasing) are mentioned, or when the user's pubspec.yaml lists super_form as a dependency and they ask for form-related code.
---

# Super Form (Flutter)

Reference for building forms with the `super_form` Flutter package — a lightweight,
non-magical form-state manager. It tracks values, errors, and touched state without
requiring external state management (Redux/Bloc/Riverpod etc.), and ships a small set
of ready-made field widgets while staying easy to extend with custom ones.

Package: https://pub.dev/packages/super_form · Examples: https://superform.dev

## Core mental model

- `SuperForm` is the form-scope widget (like Flutter's `Form`, but does more).
- Fields (e.g. `TextSuperFormField`) register themselves with the nearest `SuperForm`
  by `name` and report value/touched/error state back to it.
- Validation is **synchronous** and rule-based: each field gets a `rules: [...]` list;
  rules run in order, and the first one that returns a non-null string becomes the
  error message.
- Form state is treated as ephemeral/local — you don't need a global store. If you
  need the values elsewhere, read them in `onSubmit` and forward them yourself.

## Basic usage

1. Wrap the form fields in a `SuperForm` widget. A `GlobalKey` is optional.

```dart
SuperForm(
  validationMode: ValidationMode.onBlur,
  onSubmit: (values) {
    // values is a Map<String, dynamic> keyed by field name
    print(values.toString());
  },
  child: Column(
    children: [
      // fields go here
    ],
  ),
)
```

2. Add fields, giving each a unique `name` and optional `rules`:

```dart
TextSuperFormField(
  decoration: const InputDecoration(labelText: "Email"),
  name: "email",
  rules: [RequiredRule("Must not be empty")],
),
```

3. Trigger submission from anywhere inside the form via the `SuperForm` instance:

```dart
OutlinedButton(
  onPressed: () => SuperForm.of(context, listen: false).submit(),
  child: const Text("Sign in"),
),
```

> If the submit button (or anything else calling `SuperForm.of(context)`) lives in the
> same widget that builds `SuperForm`'s `child`, wrap that part in a `Builder` so
> `context` is scoped below the `SuperForm` and can actually find it.

## Validation rules

Rules are simple synchronous validators, each taking the error message to show on
failure. **Order matters** — validation runs top-to-bottom through the list and stops
at the first failure.

```dart
TextSuperFormField(
  decoration: const InputDecoration(labelText: "Password"),
  name: "password",
  rules: [
    RequiredRule("Must not be empty"),
    MinimumLengthRule(6, "Must be at least 6 characters"),
    CustomRule((value) {
      final strength = estimatePasswordStrength(value ?? "");
      if (strength < 0.3) return "Password is too weak";
      return null; // null/no return = passes
    }),
  ],
),
```

- Built-in rules (extend as needed): `RequiredRule`, `MinimumLengthRule`,
  `IsEqualRule`, `CustomRule` (takes a `(value) => String?` function).
- To write a reusable custom rule, extend `SuperFormFieldRule` or an existing rule
  class instead of inlining a `CustomRule` everywhere.
- Rules can be swapped at runtime — pass a different list to the field and, if it was
  already validated, it re-validates automatically.

### Validation modes

Validation always runs on submit; after that, invalid fields re-validate on every
change. Control the *initial* trigger via `SuperForm`'s `validationMode`:

| Mode | Behavior |
|---|---|
| `ValidationMode.onSubmit` (default) | Validates only when the form is submitted |
| `ValidationMode.onBlur` | Also validates when a field loses focus |
| `ValidationMode.onChange` | Also validates on every value change |

## Dynamic and virtual fields

- **Dynamic fields**: conditionally build/omit field widgets in the tree — they
  register/unregister automatically as they mount/unmount.
- **Virtual fields**: register a field with no visible control, e.g. for checkboxes
  represented elsewhere or purely programmatic values. Register it in `onInit`:

```dart
SuperForm(
  onInit: (form) {
    form.register(
      name: "termsAndConditionsAccepted",
      rules: [IsEqualRule(true, 'You need to accept terms and conditions')],
    );
  },
  child: /* ... */,
)
```

Once registered, a field (virtual or not) supports the standard operations: set
value, mark touched, trigger validation. Submitting the form validates it too.

## Programmatic interaction

Grab the form instance with `SuperForm.of(context, listen: false)` and call methods
on it directly — the field just needs to already be registered. Common pattern:
driving a field from an external picker.

```dart
showDatePicker(
  context: context,
  initialDate: DateTime.now(),
  firstDate: DateTime.now(),
  lastDate: DateTime.utc(2040),
).then((value) {
  SuperForm.of(context, listen: false).setValue("to", value);
});
```

## Displaying errors without a field widget

Most field widgets show their own errors automatically. When there's no widget for a
field (e.g. a virtual field), use `SuperFormErrorText` to render its error message
(using `errorColor` from the theme) if one exists:

```dart
SuperFormErrorText(name: "termsAndConditionsAccepted")
```

## Initial values

Pass a map of field name → initial value to `SuperForm`. Changing this map later does
**not** immediately update the live form — new initial values only apply after the
field is reset via `SuperFormState.reset()`.

```dart
SuperForm(
  initialValues: const {"quantity": 1},
  onSubmit: (values) {
    print(values.toString());
  },
  child: /* ... */,
)
```

## State restoration

Super Form supports Flutter's state restoration for primitive values and collections
of primitives:

1. Give your `WidgetsApp`/`MaterialApp` a `restorationScopeId`.
2. Give the `SuperForm` widget a `restorationId`.

Field values that can't be encoded for restoration are silently ignored. See the
survey and sign-up examples on superform.dev for a full demo.

## Design notes worth knowing

- **No external state management needed.** Super Form deliberately keeps form state
  local/ephemeral rather than pushing it into Redux/Bloc — this also makes it faster,
  since changing one field doesn't rebuild every field. You can still persist values
  yourself (e.g. in `onSubmit`) if you need to.
- **Values are typed `dynamic`.** This is an intentional tradeoff for simplicity over
  a fully generic/typed API. Don't fight it by over-engineering casts — read the
  README's FAQ framing ("Why use `dynamic`?") if the user asks why.

## When writing code with this package

- Always give every field a unique `name` string — it's the key both in `values` on
  submit and when calling `SuperForm.of(context)` methods like `setValue`.
- Prefer composing existing rules over ad-hoc validation logic scattered in
  `onChanged` callbacks — that's the point of the `rules` list.
- If the user needs a field type not shipped by the package (anything beyond
  `TextSuperFormField`), build a custom `SuperFormField`-based widget rather than
  bypassing `SuperForm` registration, so it still participates in validation/submit.
- Default to `ValidationMode.onBlur` for typical sign-up/settings forms (good UX
  balance) unless the user asks for a specific mode.
