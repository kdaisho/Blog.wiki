```ts
type PickProperties<
  Keys extends keyof ValueType,
  ValueType
> = {
  [Key in Keys]: ValueType[Key]
}

type PartOfWindow = PickProperties<
  "setTimeout" | "setInterval",
  Window
>

const win:PartOfWindow = window
win.document
// ^ tsc error
```