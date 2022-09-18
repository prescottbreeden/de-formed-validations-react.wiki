- Binding Validations to a Form
- Conditional Validation
- Co-dependent Validation
- Nested Validation Schemas
- Recursive Validation Schemas

***

## Binding Validations to a Form
De-Formed binds on top of your existing form and state flow. Adding validations to an existing form is very straightforward.

```tsx
import React from 'react';
import { useValidation } from '@de-formed/react-validations';

const usePersonValidation = () => {
  return useValidation<Person>({
    name: [
      {
        error: 'Name is required.',
        validation: ({ name }) => name.length > 0,
      }
    ],
  });
};

const PersonForm = ({ person, onChange }) => {
  const { getError, validateOnChange, validateOnBlur } = usePersonValidation();

  return (
    <>
      <div>
        <label>Name</label>
        <input
          name="name"
          onBlur={validateOnBlur(person)}
          onChange={validateOnChange(onChange, person)}
          value={person.name}
        />
        {getError('name') && <p>{getError('name')}</p>}
      </div>
    </>
  );
};
```
***

## Conditional Validation
Every validation function takes the complete object as an argument making it very simple to handle basic conditionals.

```tsx
import React from 'react';
import { useValidation } from '@de-formed/react-validations';

const usePersonValidation = () => {
  return useValidation<Person>({
    name: [
      {
        error: 'Name is required.',
        validation: ({ name }) => name.length > 0,
      },
      {
        error: ({ name }) => `${name} is not Bob Ross.',
        validation: ({ name, isBobRoss }) =>
          isBobRoss
            ? name === 'Bob Ross' 
            : true,
      },
    ],
  });
};

```
***

## Co-dependent Validation

There are times when two or more fields on a form are inextricably linked to one another, but generating separate validation messages could lead to confusion. For example, say you have a validation that is dependent on another field that stipulates _if_ "Back to the Future" is selected from a list, _then_ the only valid rating is 10/10. In this situation, a user could select a rating first, then select the movie, and the validation wouldn't trigger until after the form submission. For a small form this might be an accepted cost, but if it is a long form, it would be nice to let the user know right away that they have reached an invalid state.

Co-dependent Validation is easily accomplished by creating a function that stipulates which properties of the schema should execute with `validateAll` (see `validateTogether` below). Note that this code will aggressively display errors to a user, most instances you probably want to `validateAllIfTrue` for a co-dependent onChange event and only try to remove errors until they try to move beyond the field during a blur where you would call `validateAll` overloaded with the target fields.

```tsx
export const Example: FC = () => {

  const [state, setState] = useState<Dog>({
    name: '',
    breed: '',
    waggingTail: true,
  });

  const v = DogValidation();

  const validateTogether = (eventName: string, data: any) => {
    const properties = ['name', 'breed'];
    properties.includes(eventName) && v.validateAll(data, properties);
  };

  const handleChange = (event: any) => {
    const { name, value } = event.target;
    validateTogether(name, {...state, [name]: value});
  };

  const handleBlur = (event: any) => {
    const { name } = event.target;
    validateTogether(name, state);
  };

  const handleSubmit = (e: any) => { ... };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name</label>
        <input
          name="name"
          onBlur={handleBlur}
          onChange={handleChange}
          value={state.name}
        />
        {v.getError('name') && <p>{v.getError('name')}</p>}
      </div>
      <div>
        <label>Breed</label>
        <input
          name="breed"
          onBlur={handleBlur}
          onChange={handleChange}
          value={state.breed}
        />
        {v.getError('breed') && <p>{v.getError('breed')}</p>}
      </div>
      <button>Submit</button>
    </form>
  );
};
```

***

## Nested Schemas

Nesting is not uncommon when handling dynamic forms where a user can add as many inputs as they need. Here is a [code sandbox](https://codesandbox.io/s/pedantic-pond-neb7q) with multiple nested forms but the basic idea is sketched out below.

Phone Validation Schema
```tsx
export const PhoneValidation = () => {
  return useValidation<Phone>({
    number: [
      {
        errorMessage: 'Number is required.',
        validation: ({ number }) => number.length > 0,
      },
      {
        errorMessage: 'Can only have digits.',
        validation: ({ number }) => stringIsNumbers(number.replace(/[-.() ]/g, ''))
      },
      {
        errorMessage: 'Must be 10 digits.',
        validation: ({ number }) => number.replace(/[-.() ]/g, '').length === 10
      },
    ],
    description: [
      {
        errorMessage: 'Description is required.',
        validation: ({ description }) => description.length > 0,
      },
    ],
  });
};
```
Pet Validation Schema
```tsx
export const PetValidation = () => {
  return useValidation<Pet>({
    name: [
      {
        errorMessage: 'Name is required.',
        validation: ({ name }) => name.length > 0,
      },
    ],
    breed: [
      {
        errorMessage: 'Breed is required.',
        validation: ({ breed }) => breed.length > 0,
      },
      {
        errorMessage: 'Garfield is a Persian/Tabby',
        validation: (pet: Pet) => {
          if (isCat(pet)) {
            return matchString(pet.name, 'Garfield')
              ? matchString(pet.breed, 'Persian/Tabby')
              : true;
          }
          return true;
        },
      },
    ],
    favoriteChewToy: [
      {
        errorMessage: 'Favorite Chew Toy is required.',
        validation: (pet: Pet) => {
          return isDog(pet) ? pet.favoriteChewToy.length > 0 : true;
        },
      },
    ],
    sleepingHabits: [
      {
        errorMessage: 'Sleeping Habits is required.',
        validation: (pet: Pet) => {
          return isCat(pet) ? pet.sleepingHabits.length > 0 : true;
        },
      },
    ],
  });
};
```
Contact Validation with Nested Phone and Pet Schemas
```tsx
export const ContactValidation = () => {
  const { validateAll: validatePhone } = PhoneValidation();
  const { validateAll: validatePet } = PetValidation();
  return useValidation<Contact>({
    name: [
      {
        errorMessage: 'Name is required.',
        validation: ({ name }) => name.length > 0,
      },
      {
        errorMessage: 'Name cannot contain numbers.',
        validation: ({ name }) => containsNoNumbers(name),
      },
      {
        errorMessage: 'Name must be less than 40 characters.',
        validation: ({ name }) => stringIsLessThan(40)(name),
      },
    ],
    subscriptionEmail: [
      {
        errorMessage: 'Please provide an email.',
        validation: ({ isSubscribed, subscriptionEmail }) => {
          return isSubcribed ? stringIsNotEmpty(subscriptionEmail) : true;
        },
      },
      {
        errorMessage: 'Email is invalid.',
        validation: ({ isSubscribed, subscriptionEmail }) => {
          return isSubcribed ? emailIsValid(subscriptionEmail) : true;
        },
      },
    ],
    phones: [
      {
        errorMessage: 'Not all phones provided are valid.',
        validation: ({ phones }) => phones.map(validatePhone).every(Boolean)
      },
    ],
    dog: [
      {
        errorMessage: 'Must be a valid dog.',
        validation: validatePet,
      },
    ],
    cat: [
      {
        errorMessage: 'Must be a valid cat.',
        validation: validatePet,
      },
    ],
  });
};
```
***

## Recursive Schemas

Handling validations for recursive types is a less common edge case but certainly one that when the need arises can be a huge source of bugs and frustration to create homegrown solutions. Here is a code sandbox detailing our recommended approach [code sandbox](https://codesandbox.io/p/github/prescottbreeden/StateDebugger/inspiring-mcclintock) for dealing with a recursive types. Note: the sandbox was initially developed to showcase a dev tool called "StateDebugger" which allowed for easily viewing, copying and inserting state data into react apps so feel free to take advantage of it to help understand the examples.

***

## Handling API errors with composed forms

Composing forms and validations is a terrific approach to simplifying complex data and form logic that contains nested data types or forms that can exist in multiple slightly varying contexts. For instance you could have a user type with a form, but also an admin type with a form that extends the user type. Instead of duplicating the validations for a user, you can instead concatenate the user schema with the an admin schema and re-use the user form within the admin form. This might seem a little complex at first but it's quite simple if you're comfortable with function composition. The bigger trick is figuring out how to display the API errors when forms have no knowledge of who their parent components are.

Here is a code sandbox detailing our recommended approach [code sandbox](https://codesandbox.io/p/github/prescottbreeden/StateDebugger/inspiring-mcclintock) for handling API errors with form composition. Note: the sandbox was initially developed to showcase a dev tool called "StateDebugger" which allowed for easily viewing, copying and inserting state data into react apps so feel free to take advantage of it to help understand the examples.
