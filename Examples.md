Examples

Basic Usage
Codependent Validations
Nested Validations
Dynamic Validations
Composable Forms

***

Codependent Validation

There are times when two or more fields on a form are inextricably linked to one another, but generating separate validation messages could lead to confusion. For example, say you have a validation that is dependent on another field that stipulates _if_ "Back to the Future" is selected from a list, _then_ the only valid rating is 10/10. In this situation, a user could select a rating first, then select the movie, and the validation wouldn't trigger until after the form submission. For a small form this might be an accepted cost, but if it is a long form, it would be nice to let the user know right away that they have entered an invalid state.

Codependent Validation is easily accomplished by creating a function that stipulates which properties of the schema should execute with validateAll. See "validateTogether" below:

```tsx
import React, { useState, FC } from 'react';
import { Dog } from '...';
import { DogValidation } from '...';

export const Example2: FC = () => {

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

Nested Forms

Nesting is not uncommon when handling dynamic forms where a user can add as many inputs as they need. Here is a [code sandbox](https://codesandbox.io/s/pedantic-pond-neb7q) with multiple nested forms but the basic idea is sketched out below.

Nested Phone Validation Schema
```tsx
import { useValidation } from 'de-formed-validations';
import { replace } from 'ramda';
import { Phone } from 'types/phone.type';
import { compose } from 'utilities/general.utils';
import {
  isLength,
  stringIsNumbers,
} from 'utilities/validation.utils';

// PhoneValidation :: () -> ValidationObject<Phone>
export const PhoneValidation = () => {
  return useValidation<Phone>({
    number: [
      {
        errorMessage: 'Number is required.',
        validation: ({ number }) => number.length > 0,
      },
      {
        errorMessage: 'Can only have digits.',
        validation: ({ number }) => compose(
          stringIsNumbers,
          replace(/[-.() ]/g, '')
        )(number),
      },
      {
        errorMessage: 'Must be 10 digits.',
        validation: ({ number }) => compose(
          isLength(10),
          replace(/[-.() ]/g, '')
        )(number),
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
Nested Pet Validation Schema
```tsx
import { useValidation } from 'de-formed-validations';
import { Pet } from 'types/pet.type';
import { isCat, isDog } from 'utilities/pet.utils';
import { matchString } from 'utilities/validation.utils';

// PetValidation :: () -> ValidationObject<Pet>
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
Contact Validation:
```tsx
import { useValidation } from 'de-formed-validations';
import { map } from 'ramda';
import { Contact } from 'types/contact.type';
import { Pet } from 'types/pet.type';
import { all, compose } from 'utilities/general.utils';
import {
  containsNoNumbers,
  emailIsValid,
  stringIsLessThan,
} from 'utilities/validation.utils';
import { PetValidation } from './pet.validation';
import { PhoneValidation } from './phone.validation';

// ContactValidation :: () -> ValidationObject<Contact>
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
        validation: ({ phones }) => compose(
          all,
          map(validatePhone)
        )(phones),
      },
    ],
    dog: [
      {
        errorMessage: 'Must be a valid dog.',
        validation: (pet: Pet) => validatePet(pet),
      },
    ],
    cat: [
      {
        errorMessage: 'Must be a valid cat.',
        validation: (pet: Pet) => validatePet(pet),
      },
    ],
  });
};
```