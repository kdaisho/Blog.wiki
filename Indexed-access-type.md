## The basics

```ts
type Invalid = {
  status: number
  message: string
}

type FormError<T> = { [k: string]: T } // <- index signature

const formError: FormError<Invalid> = {}

formError.name.message = 'Name must be at least two characters'
formError.name.status = 400

formError.password.message = 'Password must be at least eight characters'
formError.password.status = 400
```