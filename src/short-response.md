# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Accessibility** is the idea of having a website implement features that accommodate any user and their possible disabilities or difficulties. Two ways that labels make our form inputs more accessible is by making areas that are clickable a larger size, or allowing text to speech to assists visually impaired users.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

The **`for`** attribute is used for `label` elements, allowing its content to be more accessible. The **`id`** is the attribute used for `input` elements, which connect the `label` element's `for` attribute to the `input` element. The `name` attribute is used to allow input data to be submitted to it's **endpoint url**.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

We use specific input types such as `type="email"` or `type="number"` to specify each piece of data and how it will be interpreted by the website, and used depending on it's context. It also allows for semantics, with each input being as specific as possible to provide clear structure for a webpage. Declaring specific input types can also help with screen readers, as well as provide built in functionality for specific types such as `type="checkbox"`, which allows for extra features in websites to present information more dynamically.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

An example of a real web application that uses a form would be facebook's sign up page. In order to access the features of facebook, such as posting, following, messaging and more, one must first enter data for account registration. The website takes your first and last name, as well as your birthday, gender, and mobile phone number or email to complete a registration. When all the registration information is proper and accepted by the website. It will use that information to sign you in, and allow you to access the features that facebook allows with an account.
