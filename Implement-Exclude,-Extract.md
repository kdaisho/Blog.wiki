```ts
type _Exclude<T, U> = T extends U ? never : T;

type _Extract<T, U> = T extends U ? U : never;

type MyColor = | "me" | "you" |[number, number] | { red: "#ff0", yellow: "#f00"}

type MyColor2 = _Exclude<MyColor, string>
//      ^ type MyColor2 = [number, number] | {red: "#ff0"; yellow: "#f00";}
// all types except "me" | "you"

type MyColor3 = _Extract<MyColor, string>
//      ^ type MyColor3 = string
```