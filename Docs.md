## Ellipsis in Documentation
### {...}
```{...}``` represents unimportant code or unspecified file locations which have been removed from the example for clarity.

***

### useValidation
React hook that receives the validation schema as its argument. Schemas are represented by a property name and an array of validation properties containing an error message and a validation function. 

Validation will return an object that contains:
* [getAllErrors](#getAllErrors)
* [getError](#getError)
* [getFieldValid](#getFieldValid)
* [isValid](#isValid)
* [resetValidationState](#resetValidationState)
* [setValidationState](#setValidationState)
* [validate](#validate)
* [validateAll](#validateAll)
* [validateAllIfTrue](#validateAllIfTrue)
* [validateIfTrue](#validateIfTrue)
* [validateOnBlur](#validateOnBlur)
* [validateOnChange](#validateOnChange)
* [validationErrors](#validationErrors)
* [validationState](#validationState)

#### Example:
```ts
import { useValidation } from '@de-formed/react-validations';

export const PersonValidation = () => useValidation<Person>({
  name: [
    {
      error: 'Name is required.',
      validation: (person: Person) => person.name.length > 0,
    },
    {
      error: 'Must only contain letters.',
      validation: (person: Person) => /^[a-zA-Z]+$/.test(person.name);,
    },
  ],
  age: [
    {
      error: 'Cannot be boomer.',
      validation: (person: Person) => person.age < 60,
    },   
  ],
  pets: [
    {
      error: 'Must have at least 1 pet.',
      validation: (person: Person) => person.pets.length > 0,
    },   
  ],
});
```
***

### validationSchema
The validationSchema defines the properties you wish to define for your validations. In most use cases, the properties on your schema will reflect the properties of the type you wish to validate. Additional properties can be defined on the schema that are unknown to the type. Adding a property on the Person validationSchema called `canSave` is valid even if `canSave` is not a known property of a Person type. The purpose behind this is to handle complex edge cases or instances when you want to provide validations for a user but you still want to allow them to save forms that are in progress with invalid or incomplete data. This provides better cohesion for your code by allowing you to define any validation requirements you need and simply calling which ones are important in the flow of your component.

Typically, it makes the most sense to pass the schema directly as the argument to [useValidation](#useValidation); however, there may be instances where defining the schema as a separate object is useful, such as when validating recursive types.

#### Example:
```tsx
const validationSchema: ValidationSchema<Person> = {
  name: [
    {
      error: 'Name is required.',
      validation: (person) => person.name.length > 0,
    },
    {
      error: 'Must only contain letters.',
      validation: (person) => /^[a-zA-Z]+$/.test(person.name);,
    },
  ],
  age: [
    {
      error: 'Cannot be boomer.',
      validation: (person) => person.age < 60,
    },   
  ],
  pets: [
    {
      error: 'Must have at least 1 pet.',
      validation: (person) => person.pets.length > 0,
    },   
  ],
}
```

### getAllErrors
Get an array of all errors stored for a property on the [validationState](#validationState). If the property does not exist on the validation schema or there are no current errors for the property, getAllErrors will return an array. Order of errors on a property on the validationState are ranked by the order in which validations are defined in the [validationSchema](#validationSchema).

#### Example:
```tsx
import { PersonValidation } from '...';
const { getAllErrors } = PersonValidation();

validate('age', { age: 70 });
```
```tsx
const errors = getAllErrors('age');
// errors --> ['Cannot be a boomer].'
```
***

### getError
Get the first error stored for a property on the [validationState](#validationState). If the property does not exist on the validation schema or there are no current errors for the property, getError will return an empty string. Order of errors on a property on the validationState are ranked by the order in which validations are defined in the [validationSchema](#validationSchema).

#### Example:
```tsx
import { PersonValidation } from '...';
const { validate } = PersonValidation();

validate('age', { age: 70 });
```
```tsx
const error = getError('age');
// error --> 'Cannot be a boomer.'
```

***

### getFieldValid
Get the current valid state stored for a property on the [validationState](#validationState). If the property does not exist on the validation schema, getFieldValid will return true by default.

#### Example:
```tsx
import { PersonValidation } from '...';
const { getFieldValid, validate } = PersonValidation();

validate('age', { age: 70 });
```
```tsx
const valid = getFieldValid('age');
// valid --> false
```

***

### isValid
A function that returns a boolean that will be true if there are no errors in the [validationState](#validationState). It takes an optional state argument if you want to evaluate a different validation state than the one it is bound to.

#### Example:
```tsx
const { isValid } = PersonValidation();
// isValid() --> true
```
***

### setValidationState
A function that will set on object on the validation state.  Useful for situations where you need to render errors from an API or if you need to manually set the validation state to a particular state.

#### Example:
```tsx
const { getError, setValidationState } = PersonValidation();
setValidationState({
  name: {
    isValid: false,
    errors: ['must be bob ross'],
  },
  age: {
    isValid: true,
    errors: [],
  },
  pets: {
    isValid: true,
    errors: [],
  },
})
const error = getError('name')
// error -> 'must be bob ross'
```
***

### resetValidationState
A function that will reset the validation state to its initial truthy state by calling the initial constructor function on the schema under the hood.  Useful for situations where either an already rendered form may dynamically receive new data on an event and the previous validation state needs to be cleared or if a form needs to be cleared of all data.

#### Example:
```tsx
import { PersonValidation } from '...';
const { resetValidationState } = PersonValidation();
```
```tsx
resetValidationState();
```
***

### validate
Executes a validation function on a value and updates the [validationState](#validationState). Returns true if all validations pass. Returns false if any validations fail. Validate is the function behind the scenes that generates all updates to the validationState.

#### Example:
```tsx
import { PersonValidation } from '...';
const { validate } = PersonValidation();

const validation = validate('name', { name: 'Bob Ross' });
// validation --> boolean
```

***

### validateAll
Reduces all keys of the validation schema to execute every validation function defined against a value and then updates the [validationState](#validationState). Returns true if all validations pass.

#### Example:
```tsx
const validation = validateAll(person);
// validation --> boolean
```

***

### validateIfTrue
Updates the [validationState](#validationState) if the validation succeeds. Returns the boolean result of the validation function. End-user research has shown that it is a best practice to avoid showing errors while a user is in the process of entering data in an input. In these patterns, onBlur or submission events will typically drive error generation, and validateIfTrue will listen for when a user reaches a valid state so any errors that are already present are immediately removed. 

```tsx
// Name is required example

state.name = '';
const validation = validateIfTrue('name', state);
// validation --> false
// validationState --> no change

state.name = 'Chuck Norris';
const validation = validateIfTrue('name', state);
// validation --> true
// validationState --> updated
```

***

### validateOnBlur
A function that takes state as an argument and returns a new function which takes an event as an argument. When the function is invoked, it will call [validate](#validate) on the property matching the name of the event.

_This function is syntactic sugar and is identical to calling **validate** on a blur event._

#### Example:
```ts
const handleBlur = handleOnBlur(state);
```
```tsx
<input name="name" onBlur={handleBlur} {...} />
```

***

### validateOnChange
A function that takes as its arguments 1) a function which receives an onChange event, 2) state, and returns a new function which takes an onChange event as an argument and calls [validateIfTrue](#validateIfTrue) on the property matching the name of the event. 

_This function is syntactic sugar and is identical to calling **validateIfTrue** from inside the onChange function._

#### Example:
```ts
const onChange = (event: any) => { ... };
const handleChange = handleOnChange(onChange, state);
```
```tsx
<input name="name" onChange={handleChange} {...} />
```

***

### validationErrors
A read-only array of strings with all current error messages in the validation state.

***

### validationState
A read-only object that tracks the validation information defined by the schema.

```tsx
interface ValidationState {
  [key: string]: {
    isValid: boolean;
    errors: string[];
  };
};
```

