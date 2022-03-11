<p align="center">
  <img src="https://user-images.githubusercontent.com/35798153/157611790-96f35e8b-ee4f-44e4-b3c9-1864900a02f2.png" />
</p>

# Getting Started with @De-Formed Validations

## What is De-Formed?

De-Formed validations is a lightweight library\*\* for building composable validations that are easy to document, easy to test, easy to implement, and easy to customize. Instead of trying to boil the ocean, De-Formed does only one thing and that is to manage a validation state based on a predefined set of predicate functions. De-Formed can be implemented with any state management and is easily extended making it spectacularly unopinionated. Think of it like lightweight, predicate-based middleware that sits between the UI and the data.

\*\* it's just a reducer with a couple built-in functions.

---
## General Architecture

### Data flow with De-Formed bound directly to DOM event
![De-Formed bound to DOM](https://user-images.githubusercontent.com/35798153/157821010-22eb308f-9d5a-4ef2-99db-ac7aadb73542.jpg)
Binding De-Formed directly to DOM events is the simplest implementation and handle the vast majority of form requirements. With this implementation, a form could be completed and functioning and validations added without changing a single line of your form logic.

### Data flow with De-Formed being managed by component event handlers
![De-Formed implemented with component logic](https://user-images.githubusercontent.com/35798153/157821040-3d3ee36c-d8ac-4bee-9b7f-260c3bc53d47.jpg)
Controlling De-Formed from component logic is more hands-on but affords the greatest amount of customization. Should you need to customize the UX on your error messaging with more precision (such as with co-dependent validations -- validations which examine multiple input fields simultaneously) then you will need to define custom handlers and control De-Formed with an event-driven approach.

### Why it is called "De-Formed"
You will notice that everything sits on top of the form in both diagrams. With de-formed, the implementation of the form itself is decoupled from the implementation of the event behavior that drive the validations. You choose what events you need to handle and what behavior is desirable, there is very little under-the-hood magic happening. The philosophy for this is simple, forms are a primary means for a user to interact with the domain of a web app, which means that forms and the data they collect are an integral part of the business domain. Such importance requires on-demand customization which is the entire point of a web framework -- to build user interfaces. De-Formed simply manages the validation behavior of forms which can become rife with technical debt, bugs, frustrated developers, and frustrated users.

---
## Validation Schema and DOM Bindings

De-Formed has two pieces to manage: the `Validation Schema` and the `DOM Bindings`.

### Validation Schema

```ts
const CrabValidationSchema = () => {
  return useValidation<Crab>({
    firstName: [
      {
        error: 'First Name is required.',
        validation: ({ firstName }) => firstName.length > 0,
      },
    ],
    lastName: [
      {
        error: 'Last Name is required.',
        validation: ({ lastName }) => firstName.length > 0,
      },
    ],
    isDancing: [
      {
        error: 'This crab should always be dancing!',
        validation: ({ isDancing }) => isDancing,
      },
    ],
  })
}
```

### React

```tsx
import { useCrabValidation } from '...'
import { transformError } from '@looker/validation'

export const CrabForm: React.FC<CrabFormProps> = ({ crab, onChange }) => {
  // extract what you need out of the validation hook
  const {
    getError,
    validateAll,
    validateOnBlur,
    validateOnChange,
  } = useCrabValidation()

  const handleSubmit = () => {
    // handle events for successful/unsuccessful validation
    if (validateAll(crab)) {
      console.log('success! heres your crab!')
    } else {
      console.log('data... bad!')
    }
  }

  // Notice there is no form tag present. How you build your form is entirely
  // up to you
  return (
    <>
      <Box mb="1rem">
        <FieldText
          label="First Name"
          name="firstName"
          onBlur={validateOnBlur(crab)}
          onChange={validateOnChange(onChange, crab)}
          value={crab.firstName}
          validationMessage={getError('firstName')}
        />
      </Box>
      <Box mb="1rem">
        <FieldText
          label="Last Name"
          name="lastName"
          onBlur={validateOnBlur(crab)}
          onChange={validateOnChange(onChange, crab)}
          value={crab.lastName}
          validationMessage={getError('lastName')}
        />
      </Box>
      <Box mb="1rem">
        <FieldCheckbox
          label="Is this crab dancing?"
          name="isDancing"
          onBlur={validateOnBlur(crab)}
          onChange={validateOnChange(onCheck, crab)}
          checked={crab.isDancing}
          validationMessage={getError('isDancing')}
        />
      </Box>
      <Button onClick={handleSubmit}>Submit</Button>
    </>
  )
}
```

## Handling API validation errors

De-Formed exposes a `setValidationState` function on the `ValidationObject` making API validations a snap. As long as the data matches the `ValidationState` type, simply pass the errors from the server directly to `setValidationState` and they will be automically updated on all relevant fields.

```ts
const { setValidationState, validateAll } = useCrabValidation()
const handleSubmit = () => {
  validateAll(crab) && submitData(crab).then(setValidationState)
}
```

---

## Understanding Your Validation Schema

### Validation Schema

To create a validation schema, create an object with properties that represent
the data type you are trying to validate:

#### Crab Type

```ts
// 🦀
export type Crab = {
  firstName: string
  lastName: string
  isDancing: boolean
}
```

#### Crab Schema

Each validation rule on the schema consists of a FieldValidation type with two attributes, an `error` and a `validation`:

```ts
{
  error: 'This is an error message',
  validation: (object) => boolean
}
```

An error can also be a function that takes the form state and returns a string:

```ts
{
  error: (object) => `${object.property} is invalid`,
  validation: (object) => boolean
}
```

These are then grouped inside an array for any properties you wish to define. In React, these will be implemented in a hook for easy re-use and testing. Angular follows the same pattern but minus the `use` hook naming convention and using the `Validation` factory function instead. Note: in order to compose validations together, the schema has to live in a function that other schemas can be wrapped inside of as a closure. This makes composing validations between frameworks very difficult, but doable with a little help from our friends if this is needed. Projects using multiple frameworks is rare and so this was not considered an a-priori in design.

```ts
// React definition
const useCrabValidation = () => {
  return useValidation<Crab>({
    firstName: [
      {
        error: 'First Name is required.',
        validation: ({ firstName }) => firstName.length > 0,
      },
    ],
    lastName: [
      {
        error: 'Last Name is required.',
        validation: ({ lastName }) => firstName.length > 0,
      },
    ],
    isDancing: [
      {
        error: 'This crab should always be dancing!',
        validation: ({ isDancing }) => isDancing,
      },
    ],
  })
}
// Node (Vanilla) definition
const CrabValidation = () => {
  return Validation<Crab>({
    firstName: [
      {
        error: 'First Name is required.',
        validation: ({ firstName }) => firstName.length > 0,
      },
    ],
    lastName: [
      {
        error: 'Last Name is required.',
        validation: ({ lastName }) => firstName.length > 0,
      },
    ],
    isDancing: [
      {
        error: 'This crab should always be dancing!',
        validation: ({ isDancing }) => isDancing,
      },
    ],
  })
}
```

Create additional validation rules by adding them to the array of the necessary property.

```ts
// CrabValidationSchema lastName property
lastName: [
  {
    error: 'Last Name is required.',
    validation: ({ lastName }) => firstName.length > 0
  },
  {
    error: 'Last Name must be ross.',
    validation: ({ firstName, lastName }) =>
      firstName === 'Bob'
        ? lastName === 'Ross'
        : true
  },
],
```

Complex business requirements around validations can be moved to their own utility for additional unit-testing and readability to avoid inlining complex logic:

```ts
/**
 * It has been brought to our attention that the following crabs apparently
 * should never dance
 */
const crabsThatNeverDance = ({ firstName, lastName, isDancing }: Crab) => {
  return ['Govenor Crabinator', 'Grumpy Crab', 'Crab Pepe'].every(
    (name: string) => {
      if (`${firstName} ${lastName}` === name) {
        return isDancing === false
      } else {
        return true
      }
    }
  )
}
```

These can be directly applied to the schema provided they take an object of the annotated type:

```ts
// CrabValidationSchema isDancing property
isDancing: [
  {
    error: 'This crab never dances. Please name a crab that can dance.',
    validation: crabsThatNeverDance,
  },
]
```

### Important !!

The type anotation here is for the data that will be the **_argument_** for your validation functions. It does not define the properties that can be added to the schema. There are two benefits to this:

1. It allows for creating highly specialized validations that only run in very limited circumstances. For example, this is helpful is when the intersection of two or more validations require simultaneous evaluation but are not specifically tied to any singular field.
2. It is resilient to types that might change only slightly (e.g. if a new flag is added, you don't have to modify your validations unless that flag affects how data is validated).
3. It allows for polymorphic validation schemas.
4. It reinforces the idea that you only have to create rules that matter.

As a result, both of the following schemas are perfectly legal:

```ts
// your 99% use-case, where the schema is a partial of the type annotation
const CrabValidationSchema = () => {
  return useValidation<Crab>({
    firstName: [
      {
        error: 'First Name is required.',
        validation: ({ firstName }) => firstName.length > 0,
      },
    ],
  })
}

// your 1% use-case, where the schema has properties that do not exist on the type annotation. 
// Note: by default, deformed validates all properties on the schema, so if a validation on the 
// schema should only run in specific circumstances you will need to use the optional parameter 
// on `validateAll` and list the properties you want to run in order to ignore the properties 
// that don't need to run. Visit the documentation for more details.

const CrabValidationSchema = () => {
  return useValidation<Crab>({
    preSubmitValidation: [
      {
        error: 'Your crab is does not meet minimum requirements.',
        validation: crab => [crab.firstName, crab.isDancing].every(Boolean),
      },
    ],
  })
}
```

Polymorphic validations are suprisingly useful when a type is overloaded with optional properties that exist based on an additional context. Anytime objects can exist in various possible states with different properties that affect their validation requirements, we can avoid duplication by defining predicates to determine if a validation rule should be evaluated.

```ts
// types
enum PET_TYPE_ENUM {
  UNKNOWN = 0,
  CAT = 1,
  DOG = 2,
  CRAB = 3,
}
interface Pet {
  petTypeId: PET_TYPE_ENUM
  sleepingHabits?: string
  favoriteChewToy?: string
  isDancing?: boolean
}
interface Cat extends Pet {
  sleepingHabits: string
}
interface Dog extends Pet {
  favoriteChewToy: string
}
interface Crab extends Pet {
  isDancing: boolean
}

// predicates
const isCat: (p: Pet) => boolean = flow(
  get('petTypeId'),
  equals(PET_TYPE_ENUM.CAT)
)
const isDog: (p: Pet) => boolean = flow(
  get('petTypeId'),
  equals(PET_TYPE_ENUM.DOG)
)
const isCrab: (p: Pet) => boolean = flow(
  get('petTypeId'),
  equals(PET_TYPE_ENUM.CRAB)
)

// schema
const PetValidationSchema = () => {
  return useValidation<Pet>({
    favoriteChewToy: [
      {
        error: 'Favorite Chew Toy is required.',
        validation: ifElse(
          isDog,
          flow(get('favoriteChewToy'), stringIsNotEmpty),
          always(true)
        ),
      },
    ],
    sleepingHabits: [
      {
        error: 'Sleeping Habits is required.',
        validation: ifElse(
          isCat,
          flow(get('sleepingHabits'), stringIsNotEmpty),
          always(true)
        ),
      },
    ],
    isDancing: [
      {
        error: 'Crabs should always be dancing',
        validation: ifElse(
          isCrab,
          flow(get('isDancing'), eq(true)),
          always(true)
        ),
      },
    ],
  })
}
```

---

## Asynchronous Validations

De-Formed does not support asynchronous validations for the following reasons:

1. Asynchronous validations are only required if the potential lack of integrity of a form will impede a user from continuing to interact and supply additional information on the form. These circumstances are rare and far too important to abstract behind the scenes where potential errors might become more difficult to debug.
2. There are too many moving parts to anticipate the requirements of an asynchronous validation without significant overhead that will poorly abstract the problem without becoming a leaky mess. Such moving parts include, but are not limited to: 
    1. handling loading states
    2. handling API errors and integrating them with an application's preferred strategy of displaying errors to a user
    3. potential a11y issues that lower the consistency of application error handling around API requests
    4. properly handling debouncing and being able to customize debouncing since inputs can have a high degree of variance in the number of events they produce (e.g. a checkbox field vs a textarea field vs a select box being used with keyboard controls)
3. Asynchronous validations open the door to causing validation operations to be potentially blocking. 
4. Asynchronous validations remove the ability to unit-test validation schemas unless they are mocked, however, the data being mocked will be assumed based on the behavior of the API, thus making tests brittle against changes in API logic that does the actual validation. 
5. If validations are not synchronous, you lose the ability to use validation functions in control flow which is an invaluable feature
6. All forms already have asynchronous validations with the submit button.

By the time all of these concerns are addressed, there would be no remaining encapsulation of the functionality of the library. All of these issues are seen throughout existing form libraries that offer asynchronous validations which are riddled with open issues, bugs, and often implemented at the expense of the UX. You will be hard pressed to find an average user who leapt with joy that an error was delivered to them faster, before they hit submit, while they were still working on filling out their data in a form, however it is not hard to find a user who leaps with joy when a form auto-saves their progress. It is easy to forget who we are programming for. 

Ultimately, if the asynchronous validation is simple, it can easily be implemented in the form component and if it is complex, it probably would require being implemented in isolation regardless.  

### Example Async Validation

```tsx
export const SignupForm: React.FC<FormProps> = ({ onChange, user }) => {
  const {
    getError,
    validate,
    validateAll,
    validateOnBlur,
    validateOnChange
  } = useUserValidation();

  const [duplicateUser, setDuplicateUser] = React.useState<boolean>(false);

  const checkDatabaseForEmail = () =>
    query(user.email)
      .then(setDuplicateUser)
      .catch(() => undefined /* handle error */);

  const handleEmailBlur = (event: React.ChangeEvent<HTMLInputElement>) => {
    const updatedData = { ...user, ...eventNameValue(event) };
    validate('email', updatedData) && checkDatabaseForEmail();
  };

  const handleSubmit = () => {
    if (duplicateUser) {
      // short circuit attempt to validate data
    } else if (validateAll(user)) {
      // validations passed, do submit stuff
    } else {
      // validations failed, do oopsy stuff
    }
  };

  // Note: this is a terrible practice, you're notifying a potential bad actor
  // about sensitive information stored in your database, it's a common example
  // but please don't do this
  const renderEmailError = duplicateUser ? (
    <p>This email is already registered.</p>
  ) : (
    getError('email') && <p>{getError('email')}</p>
  );

  return (
    <>
      <input
        name="username"
        onBlur={validateOnBlur(user)}
        onChange={validateOnChange(onChange, user)}
        value={user.username}
      />
      {getError('username') && <p>{getError('username')}</p>}
      <input
        name="email"
        onBlur={handleEmailBlur}
        onChange={validateOnChange(onChange, user)}
        type="email"
        value={user.age}
      />
      {renderEmailError}
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
};
```

However, with that said, if your application would benefit from an asynchronous validation abstraction, De-Formed is completely open for extension. Grab the constructor functions from `@De-Formed/base` that accompanies this package and modify the React implementation to meet the needs of your application as it is much easier to tackle the listed hurdles for a single application than it is for any potential application.

---

## Creating New Implementations

De-Formed is built with a layer of abstraction that has no care in the world for how you wish to handle state management for validations. Each property of the `ValidationObject` comes with a constructor function that accepts three things:

- State Getter
- State Setter
- Validation Schema

These three pieces are encapsulated at run time allowing complete flexibility in how you wish to implement state.

---

## Customizing Validation Behavior

`validateOnBlur` and `validateOnChange` are syntactic-sugar that automagically wraps the name of the event and passes it to `validate` (in the case of a blur event) and `validateIfTrue` (in the case of a change event). This creates a default behavior that errors will only be shown once a user has completed entering data on a field and moved on to the next, however errors will be immediately removed once validations are passing for the field. If it is necessary to customize this behavior, simply build what you need with the exposed API. Enough is exposed to create any kind of behavior desired.

--- 

## DRY it up

The devil is in the repetition, and removing repetition is an important mindset for any codebase. There are two primary strategies that you can leverage to apply the same principle to your schema generation. If we look at the following schema, we might decide this is too much repetition for our liking:

```tsx
export const useUserValidation = () => {
  return useValidation<User>({
    firstName: [
      {
        error: 'First name is required',
        validation: ({ firstName }) => firstName.trim().length > 0,
      },
    ],
    lastName: [
      {
        error: 'Last name is required',
        validation: ({ lastName }) => lastName.trim().length > 0,
      },
    ],
  })
}
```

### Move common validations to their own utilities

When we find ourselves reusing the same validation logic, it is a good idea to start generating common validation functions that suit your domain.

```tsx
// validation utils file
export const stringIsNotEmpty = (value: string) => value.trim().length > 0

// back in our schema definition
export const useUserValidation = () => {
  return useValidation<User>({
    firstName: [
      {
        error: 'First name is required',
        validation: ({ firstName }) => stringIsNotEmpty(firstName),
      },
    ],
    lastName: [
      {
        error: 'Last name is required',
        validation: ({ lastName }) => stringIsNotEmpty(lastName),
      },
    ],
  })
}
```
If you're into functional programming, go ham!
```tsx
export const useUserValidation = () => {
  return useValidation<User>({
    firstName: [
      {
        error: 'First name is required',
        validation: pipe(get('firstName'), stringIsNotEmpty),
      },
    ],
    lastName: [
      {
        error: 'Last name is required',
        validation: pipe(get('lastName'), stringIsNotEmpty),
      },
    ],
  })
}
```
### Create a ValidationProps factory function

We might look at this and think it's still too much repetition for our liking, so let's take it a step further and create a `ValidationProps` factory:

```tsx
// in a utils file (note: types import from @de-formed/base)
const stringRequiredValidation = <T>(property: string): ValidationProps<T> => ({
  error: `${titleCase(property)} is required`,
  validation: pipe(get(property), stringIsNotEmpty),
})

// back in our schema
export const useUserValidation = () => {
  return useValidation<User>({
    firstName: [stringRequiredValidation('firstName')],
    lastName: [stringRequiredValidation('lastName')],
  })
}
```

You would need to decide for yourself how you want `titleCase` to behave; the take-away here is that since there is no magic happening under the hood, you can customize your implementation however suits your preference. There was a lot of deliberation about how much De-Formed should offer out of the box and ultimately it makes the most sense to let more advanced developers create their own abstractions that suit the domain of their application.