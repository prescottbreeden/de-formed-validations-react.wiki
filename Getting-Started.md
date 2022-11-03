<p align="center">
  <img src="https://user-images.githubusercontent.com/35798153/157611790-96f35e8b-ee4f-44e4-b3c9-1864900a02f2.png" />
</p>

# Guided Walkthrough

## What is De-Formed?

De-Formed validations is a lightweight library\*\* for building composable
validations that are easy to document, test, implement, and customize. Instead
of trying to boil the ocean for a cup of hot water, De-Formed does only one
thing and that is to manage a validation state based on a predefined set of
predicate functions. De-Formed can be implemented with any state management and
is easily extended making it unopinionated by default.

\*\* it's just a reducer with a couple built-in functions.

---
## General Architecture

### Data flow with De-Formed bound directly to DOM event
![De-Formed bound to DOM](https://user-images.githubusercontent.com/35798153/157821010-22eb308f-9d5a-4ef2-99db-ac7aadb73542.jpg)
Binding De-Formed directly to DOM events is the simplest implementation and
handle the majority of form requirements. With this implementation, a
fully-functioning form can add validations without changing any of the form
logic.

### Data flow with De-Formed being managed by component event handlers
![De-Formed implemented with component logic](https://user-images.githubusercontent.com/35798153/157821040-3d3ee36c-d8ac-4bee-9b7f-260c3bc53d47.jpg)
Controlling De-Formed from component logic is more hands-on but affords the
greatest amount of customization. Should you need to customize the UX on your
error messaging with more precision (e.g., validating multiple fields
simultaneously) then you will need to define custom handlers.


### Why it is called "De-Formed"
You will notice that everything sits on top of the form in both diagrams. With
De-formed, the implementation of the form itself is decoupled from the
implementation of the event behavior that drive the validations. You choose
what events you need to handle and what behavior is desirable, there is very
little under-the-hood magic happening. The philosophy for this is simple, forms
are a primary means for a user to interact with the domain of a web app, which
means that forms and the data they collect are an integral part of the business
domain. Such importance requires on-demand customization which is the entire
point of a web framework -- to build user interfaces. De-Formed simply manages
the validation state of data which is the most tedious part of creating a great
user experience.

---

## Validation Schema

The validation schema is on object that defines a list of validation rules for
any given key. Each validation rule consists of the error to display to a user
and a function that returns true or false. Error messages can be passed a
function to generate dynamic error messages depending on the state of the data.

```ts
{
  email: [
    {
      error: 'Email is required.',
      validation: ({ email }) => email.trim().length > 0,
    },
    {
    error: ({ email }) => `"${email}" is not a valid email.`,
      validation: ({ email, name }) =>
        name === 'bob ross' ? email === 'bob.ross@gmail.com' : true
    },
  ],
}
```

To instantiate @De-Formed, pass a validation schema to the constructor. We
highly recommend wrapping your schema constructors in a function call. This
will make it easier to compose and reuse across your application:

```ts
import { useValidation } from '@de-formed/react-validations'

cosnt personValidation = () => {
  return useValidation<Person>({
    email: [
      {
        error: 'Email is required.',
        validation: ({ email }) => email.trim().length > 0,
      },
      {
        error: ({ email }) => `"${email}" is not a valid email.`,
        validation: ({ email, name }) =>
          name === 'bob ross' ? email === 'bob.ross@gmail.com' : true,
      },
    ],
  })
}
```

---

## Conditional Validation with Polymorphic Types

There are times where a single form can encapsulate the creation or editing of
different domain types that are grouped into a super type, such as a Pet form
that could be for various types of pets with different validation requirements:

```ts
// schema using the React Hook
export const petValidationSchema = () => {
  return useValidation<Pet>({
    favoriteChewToy: [
      {
        error: 'Favorite Chew Toy is required.',
        validation: (pet) => (isDog(pet) ? !!pet.favoriteChewToy : true),
      },
    ],
    sleepingHabits: [
      {
        error: 'Sleeping Habits is required.',
        validation: (pet) => (isCat(pet) ? !!pet.sleepingHabits : true),
      },
    ],
    isDancing: [
      {
        error: 'Crabs should always be dancing',
        validation: (pet) => (isCrab(pet) ? pet.isDancing : true),
      },
    ],
  })
}
```

---

## Flexible Schema Definitions

The @De-Formed schema is designed to be logical but flexible. The type provided
to the constructor does not restrict the rules that can be applied. This allows
developers to handle complex validation requirements with various approaches.

```ts
// our Blog type
type Blog = {
  title: string
  author: string
  content: string
  terms: boolean
  status: 'draft' | 'published'
}
```

Requirements for publishing a blog vs auto-saving:

Approach #1 -- create a schema that defines our publishing validations but has
an additional rule for auto-saving:

```ts
import { required, is } from '@de-formed/base'
import { useValidation } from '@de-formed/react-validations'

// react hook example with auto-props
const useBlogValidation = () => {
  return useValidation<Blog>({
    title: [required()],
    author: [required()],
    content: [required()],
    terms: [is(true)],
    canAutoSave: [ // <-- notice this key does not exist in the Blog type
      {
        error: 'Please provide a title before saving your progress',
        validation: ({ title, status }) =>
          title.trim().length > 0 && status === 'draft',
      },
    ],
  })
}
```

```ts
// inside a React Component
const { validate } = useBlogValidation()

const autoSave = () => {
  if (validate('canAutoSave', blog)) {
    // auto save logic
  }
}

const publish = () => {
  // use the overloads for validateAll to call the validations for publishing
  if (validateAll(blog, ['title', 'author', 'content', 'terms'])) {
    // publish blog logic
  }
}
```

This approach might make the most sense in some scenarios, but an alternative
might be to compose our blog validation with another schema to handle
auto-saving versus publishing.

Approach #2 -- compose validation requirements into two schemas

_Note that this example is using [Auto-Props](#auto-props)_

```ts
const useBlogValidation = () => {
  return useValidation<Blog>({
    title: [required()],
    author: [required()],
    content: [required()],
    terms: [is(true)],
  })
}
```

```ts
// new schema with dedicated auto-save and publish validations composed with
// blog validations
const useBlogSubmitValidation = () => {
  const { validateAll } = useBlogValidation()

  return useValidation<Blog>({
    canAutoSave: [
      {
        error: 'Blogs must be in draft and contain a title to be saved.',
        validation: ({ title, status }) =>
          title.trim().length > 0 && status === 'draft',
      },
    ],
    canPublish: [
      {
        error: 'Not all requirements have been met for publishing.',
        validation: (blog) => validateAll(blog),
      },
    ],
  })
}
```

```ts
// inside a React Component
const { validate } = useBlogSubmitValidation()

const autoSave = () => {
  if (validate('canAutoSave', blog)) {
    // auto save logic
  }
}

const publish = () => {
  if (validate('canPublish', blog)) {
    // publish blog logic
  }
}
```

An advantage here is that the rules are now more declarative and
self-documenting. It is clear to see A) what is a valid blog, B) what are the
requirements to auto-save, and C) what are the requirements to publish. All of
these requirements encapsulated within a hook and easily re-shared with other
components that might need to do similar validation checks.

---

## Composing Forms with Validations

In the previous example, we showed how you can be more expressive with composition
as validation requirements become more complex. However, if all we communicated
to a user was `Not all requirements have been met for publishing.` we would be
providing a very poor experience. However, we can compose forms just the same
as we composed our validation schemas.

To do this, we will create two different abstractions:

- a Blog Form
- a Blog Controller

The form will contain our blog validations and provide user feedback, while the
blog controller will contain auto-saving and publishing logic. We can then
communicate to our form when it needs to display all errors to a user due to an
event outside the form itself.

```tsx
// BlogController.tsx
const BlogController = () => {
  const [blog, setBlog] = React.useState<Blog>({
    /** initial blog state **/
  })
  const [publishFailed, setPublishFailed] = React.useState<boolean>(false)
  const { getError, validate } = useBlogSubmitValidation()

  const onChange = (data: Partial<Blog>) =>
    setBlog((prev) => ({ ...prev, ...data }))

  const publish = () => {
    if (validate('canPublish', blog)) {
      setPublishFailed(false)
      // publish blog logic
    } else {
      setPublishFailed(true)
    }
  }

  return (
    <>
      <h2>Edit Blog</h2>
      <div role="form">
        <BlogForm
          data={blog}
          onChange={onChange}
          publishFailed={publishFailed}
        />
        <button onClick={publish}>Publish Blog</button>
        {getError('canPublish') && <p>{getError('canPublish')}</p>}
      </div>
    </>
  )
}
```

```tsx
// BlogForm.tsx
const BlogForm = ({ data, onChange, publishFailed }) => {
  // instantiate our blog validations
  const { getError, validateOnChange, validateOnBlur, validateAll } =
    useBlogValidation()

  // create an onchange handler that can transform an event into a partial
  const handleChange = (event) =>
    onChange({
      [event.target.name]: [event.target.value],
    })

  // listen for publish failed events
  React.useEffect(() => {
    if(publishFailed) validateAll(data)
  }, [publishFailed])

  return (
    <>
      <div>
        <label htmlFor="title">Blog Title</label>
        <input
          id="title"
          name="title"
          onBlur={validateOnBlur(data)}
          onChange={validateOnChange(handleChange, data)}
          value={data.title}
        />
        {getError('title') && <p>{getError('title')}</p>}
      </div>
      <div>
        <label htmlFor="author">Author</label>
        <input
          id="author"
          name="author"
          onBlur={validateOnBlur(data)}
          onChange={validateOnChange(handleChange, data)}
          value={data.author}
        />
        {getError('author') && <p>{getError('author')}</p>}
      </div>
      <div>
        <label htmlFor="content">Content</label>
        <input
          id="content"
          name="content"
          onBlur={validateOnBlur(data)}
          onChange={validateOnChange(handleChange, data)}
          value={data.content}
        />
        {getError('content') && <p>{getError('content')}</p>}
      </div>
    </>
  )
}
```

Now when a publish event fails, the child form is notified to run its
validations to provide feedback to the user about what specifically failed.
This pattern can be used to generate form partials that can be reused and
composed in as many parts of the application as necessary.

In addition, all of the form logic is decoupled from the validation logic.
@De-Formed can be easily removed or updated with different validation
requirements without affecting the data flow of the form.

Lastly, customizing the behavior of the validations is the most important aspect
of creating a great user experience. @De-Formed provides complete control over
how you wish validation behavior to occur. For example, if we don't want
content validations to fire onBlur events, we simply remove the binding on the
content input.

Here is an extended
[codesandbox](https://codesandbox.io/s/epic-water-xgwk4?file=/src/components/CreateUser.component.tsx)
example that kicks out the jams on what you can do with composable forms when
the need arises.

---

## A Quick Note on Form Tags

We do not use the semantic `<form>` tag in our examples. Form tags make
re-using and composing forms difficult as it is invalid for a form tag to be
nested within another form tag. Furthermore, form tags do not provide any
necessary accessibility for the web. Form tags are treated by assistive
technology as landmarks that can be jumped to (much like \<nav\>), however, these
roles are mostly useful in cases where you _want_ to make a form an explicit
landmark. There is no a11y requirement that all forms need to be landmarks, but
if you wish for a form to be, you can wrap a container div containing the child
form(s) with a `role="form"` tag. However, this simply tells a screen reader
there is a form region. There are numerous ways to provide enhanced a11y for
declaring regions than purely through declaring a region as a generic entity,
especially if there are multiple forms on a page. This might seem polemical to
challenge the notion of semantic HTML but not all useful regions have semantic
HTML tags to accompany them (e.g., `role="banner"` or `role="search"`) and so
it is important to explicitly think about how best to convey to assistive
technology regions that are important for a user to quickly navigate.
[More on web accessibility for forms.](https://www.w3.org/WAI/tutorials/forms/)

---

## Co-Dependent Validations

Because @De-Formed provides complete control over what validations you want to
run at any given event, creating user experiences with co-dependent validations
is a breeze.

Let's take an example where we have a multi-input form element that selects a
type of measurement, with a second input that chooses a particular value. Our
validation requirements are pretty strict in this case, where depending on the
measurement, only some values are acceptable.

```ts
type Quanity = {
  measurement: 'height' | 'length' | 'width'
  value: number
  // imagine there are additional properties but these are the two that are co-dependent
}
const useQuantityValidation = () => {
  return useValidation<Quantity>({
    value: [
      {
        error: 'height must be between 4 and 20',
        validation: ({ measurement, value }) =>
          measurement === 'height' ? value >= 4 <= 20 : true
      },
      {
        error: 'length must be between 8 and 42',
        validation: ({ measurement, value }) =>
          measurement === 'length' ? value >= 8 <= 42 : true
      },
      {
        error: 'width must be between 10 and 12',
        validation: ({ measurement, value }) =>
          measurement === 'width' ? value >= 10 <= 12 : true
      },
    ]
  }),
}
```

Each time a user changes the measurement select box, we want to run the value
validations so that they don't continue with the form until the value is valid
according to the measurement selected:

```tsx
const QuantityForm = () => {
  const [quantity, setQuantity] = React.useState<Quantity>({
    measurement: ''
    value: 0
  })

  // we are going to forgo the auto-magic methods and build our own use case
  const { getError, validate, validateIfDirty } = useQuantityValidation()

  const handleChange = (data: Partial<Quantity>) =>
    setQuantity(prev => ({ ...prev, ...data }))

  const validateOnChange = (event) => {
    cosnt updated = { ...quantity, [event.target.name]: event.target.value }
    if (event.target.name === 'measurement') {
      validateAllIfDirty(updated, ['measurement', 'value'])
    } else {
      validateIfDirty(event.target.name, updated)
    }
    onChange(updated)
  }

  const validateOnBlur = (event) => {
    cosnt updated = { ...quantity, [event.target.name]: event.target.value }
    if (event.target.name === 'measurement') {
      validateAll(updated, ['measurement', 'value'])
    } else {
      validate(event.target.name, updated)
    }
  }

  return (
    <>
      <select
        name="measurement"
        onBlur={ValidateOnBlur}
        onChange={validateOnChange}
        value={quantity.measurement}
      >
        <option value="height">Height</option>
        <option value="length">Length</option>
        <option value="width">Width</option>
      </select>
      <input
        name="value"
        onBlur={validateOnBlur}
        onChange={validateOnChange}
        type="number"
        value={quantity.value}
      />
      {getError('value') && <p>{getError('value')</p>}}
      {/** other inputs **/}
    </>
  )
}
```

Under the hood, `validateOnChange` and `validateOnBlur` run `validateIfDirty`
and `validate` respectively, but just snag the event name from the event to
look up what validations it should run. Here, we leveraged the same idea but
customized it so that one particular event name always fires two validations.

The important point here is that no matter what the UX of your validations you
want to create is, @De-Formed gives you tremendous customization options.

---

## Yup Compatible

```ts
const schema = Yup.object({
  name: Yup.string()
    .required('Name is required.')
    .test({
      message: 'Cannot be bob.',
      test: (value: string | undefined) => value !== 'bob',
    })
    .when('dingo', {
      is: true,
      then: Yup.string().test({
        message: 'Must be dingo.',
        test: (value: string | undefined) => value === 'dingo',
      }),
    }),
  age: Yup.number().test({
    message: 'Must be 42 or older.',
    test: (value: number | undefined) => (value ? value >= 42 : false),
  }),
  agreement: Yup.boolean().isTrue('Must accept terms'),
})
```

If you are already using Yup or wish to use its schema design, simply pass your
Yup schema to @De-Formed with the following config option:

```ts
const v = Validation(schema, { yup: true })
```

---

## Auto-Props

Auto-props are functions that apply simple validation rules for strings and
numbers.

**_Auto-props only work for keys of a schema that match the name of a property on
the state._**

```ts
type Person = {
  name: string
  age: number
  agreement: boolean
}

// valid use of auto-props
const personValidation = () => {
  return Validation<Person>({
    name: [required(), shorterThan(12)],
    age: [min(42), max(100)],
    agreement: [is(true, 'Must accept terms.')],
  })
}

// invalid use of auto-props
const personValidation = () => {
  return Validation<Person>({
    name: [required(), shorterThan(12)],
    age: [min(42), max(100)],
    agreement: [is(true, 'Must accept terms.')],
    isAwesome: [required()], // <-- `isAwesome` doesn't exist on a Person object
  })
}
```

Auto-props are ignored when the key they are defined on does not exist on the
object being validated. The reason for this is that under the hood, auto-props
are passed the value of a property from the object state directly and are not
intended to handle conditional validations which custom keys are intended for.
Because auto-props are designed to also handle optional properties, the only
way to handle `undefined` as a value versus `undefined` as a missing property
is to ignore the auto-prop if the target property is not defined on the object
being validated.

```ts
// invalid schema fixed
const personValidation = () => {
  return Validation<Person>({
    name: [required(), shorterThan(12)],
    age: [min(42), max(100)],
    agreement: [is(true, 'Must accept terms.')],
    isAwesome: [
      {
        error: ({ name }) => `${name} is not awesome.`,
        validation: ({ name }) => name === 'Bob Ross',
      },
    ],
  })
}
```

Available Auto-props are:

- `required` (string/number)
- `matches` (string)
- `shorterThan` (string)
- `longerThan` (string)
- `min` (number)
- `max` (number)
- `is` (any type, also accepts a predicate function)

Auto-props are great for handling very simple rules, however more complex
validations should use the explicit schema format:

```ts
const PersonValidation = () =>
  Validation<Person>({
    name: [
      required(),
      {
        error: 'Cannot be bob.',
        validation: ({ name }) => name !== 'bob',
      },
      {
        error: ({ name }) => `${name} must be dingo.`,
        validation: ({ dingo, name }) => (dingo ? name === 'dingo' : true),
      },
    ],
    age: [min(42, 'Must be 42 or older.')],
    agreement: [is(true, 'Must accept terms')],
  })
```

---

## Handling API validation errors

De-Formed exposes a `setValidationState` function on the `ValidationObject`
making API validations a snap. As long as the data matches the
`ValidationState` type, simply pass the errors from the server directly to
`setValidationState` and they will be automically updated on all relevant
fields.

```ts
const { setValidationState, validateAll } = useCrabValidation()
const handleSubmit = () => {
  validateAll(crab) && submitData(crab).then(setValidationState)
}
```

---
## Async Validations

All validation functions for @De-Formed are synchronous for performance and
simplicity. Validations that require asynchronous logic can be abstracted to a
process before running your validation checks.

- better encapsulation around your validation state
- allows validation state to be used in control flow
- requires developers to handle their own blocking application states (e.g., loading, processing, pre-flight checks, etc.).

---

