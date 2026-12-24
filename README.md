# React Fundamentals

A study project with 13 small exercises on the basics of React, all shown as cards on a single page.

## Exercises

Each card is numbered in the order it was studied. The page lists the newest first.

| # | Exercise | What it practices | Code |
|---|----------|-------------------|------|
| 01 | First component | A function component that renders a local value | [basics/First.jsx](src/components/basics/First.jsx) |
| 02 | Component with parameters | Passing data through props | [basics/WithParameters.jsx](src/components/basics/WithParameters.jsx) |
| 03 | Fragment | Returning several elements without a wrapper | [basics/Fragment.jsx](src/components/basics/Fragment.jsx) |
| 04 | Random number | A random integer between two props | [basics/Random.jsx](src/components/basics/Random.jsx) |
| 05 | Components with children | `children` and `cloneElement` to share a parent's props | [basics/Family.jsx](src/components/basics/Family.jsx) |
| 06 | Students list | Rendering a list with `map` and `key` | [repeat/ListStudents.jsx](src/components/repeat/ListStudents.jsx) |
| 07 | Products table | Rendering table rows from data | [repeat/ProductsTable.jsx](src/components/repeat/ProductsTable.jsx) |
| 08 | Conditional rendering | A ternary and a custom `If`/`Else` component | [conditional/](src/components/conditional) |
| 09 | Direct communication | Parent to child, through props | [comunication/DirectFather.jsx](src/components/comunication/DirectFather.jsx) |
| 10 | Indirect communication | Child to parent, through a callback | [comunication/IndirectFather.jsx](src/components/comunication/IndirectFather.jsx) |
| 11 | Controlled component | Inputs driven by state, compared with read-only and uncontrolled ones | [form/Input.jsx](src/components/form/Input.jsx) |
| 12 | Counter | A class component split into display, step input and buttons | [counter/](src/components/counter) |
| 13 | Mega | A lottery number generator: 5 to 12 unique numbers from 1 to 60 | [mega/Mega.jsx](src/components/mega/Mega.jsx) |

## Stack

- React 18
- Create React App (`react-scripts` 5)
- JavaScript and JSX
- Plain CSS with Flexbox

## Project structure

```
src/
  App.jsx          page with one card per exercise
  index.js         React entry point
  components/
    basics/        exercises 01 to 05
    repeat/        exercises 06 and 07
    conditional/   exercise 08
    comunication/  exercises 09 and 10
    form/          exercise 11
    counter/       exercise 12
    mega/          exercise 13
    layout/        the Card component that wraps each exercise
  data/            sample students and products
```

## Running locally

You need Node.js and npm. No environment variables are required.

```bash
git clone https://github.com/lucashparis/react-fundamentals.git
cd react-fundamentals
npm ci
npm start
```

The app runs at [http://localhost:3000](http://localhost:3000).

To create a production build:

```bash
npm run build
```

## Status

This is a learning project and is not deployed. It has no automated tests, and Create React App is [no longer recommended](https://react.dev/blog/2025/02/14/sunsetting-create-react-app) for new projects.

## License

[MIT](LICENSE). The React logo icons in `public/` come from the Create React App template. They are not covered by this license, and this project is not affiliated with the owners of the React brand.
