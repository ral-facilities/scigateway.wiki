This page provides all the architectural decisions for the system - this may be decisions where there are multiple valid choices but for certain reasons one option is chosen over the others.

This list of ADRs also retains historical decisions to show how decisions have changed over time and the reason for that change - this prevents cyclical decisions due to knowledge being lost.

Possible status values are `proposed`, `accepted`, `rejected`, `deprecated`, `superseded`.

## ADRs

### 1. The frontend technology will be React
**Status:** accepted

**Context:**
There are multiple frontend technologies available; React, Vue or Angular - one of them needs to be chosen to write the DAaaS frontend and its plugins in.

**Decision:**
React will be the chosen technology for the frontend as it is best suited to large scale apps, has the most community support and combines well with other technologies allowing it to stay current.

**Consequences:**
The DAaaS frontend and any plugins centrally developed will be developed using React.

-----------

### 2. Redux for React App State Store
**Status:** accepted

**Context:**
Building a complex web application brings challenges around how to manage state.

**Decision:**
We have decided to adopt the Redux architecture to provide a clean separation between our views, actions and state store.

**Consequences:**
No foreseen consequences of this choice.

-----------

### 3. The frontend will use Material-UI components
**Status:** accepted

**Context:**
There are multiple UI widget libraries available:
- [Material-UI](https://material-ui.com/).
- [React Bootstrap](https://react-bootstrap.github.io/)

**Decision:**
Material-UI will be used for a standard component library.

**Consequences:**
The library 
- implements Google's material design, 
- offers a wide range of standard widgets, 
- has very good online documentation,
- is actively supported,
- npm libraries available that offer integration with Redux [react-redux](https://github.com/reduxjs/react-redux) 
- is a de-facto industry standard for React UIs

-----------