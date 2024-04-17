```ts
// set up
class Fish {
  swim() {}
}

class Bird {
  fly() {}
}

function getSmallPet() {
  if (Math.random() > .5) {
    return new Fish()
  } else {
    return new Bird()
  }
}
```

## With type predicates
```ts
// apply type predicates
function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

// application
const pet = getSmallPet();
 
if (isFish(pet)) {
  pet.swim();
} else {
  pet.fly();
}
```

## Without type predicates

```ts
// no type predicates
function isFish(pet: Fish | Bird) {
  return (pet as Fish).swim !== undefined;
}

// application
const pet = getSmallPet();
 
if (isFish(pet)) {
  pet.swim();
    // ^ Property 'swim' does not exist on type 'Fish | Bird'. Property 'swim' does not exist on type 'Bird'. (2339)
} else {
  pet.fly();
    // ^ Property 'fly' does not exist on type 'Fish | Bird'. Property 'fly' does not exist on type 'Fish'. (2339)
}
```