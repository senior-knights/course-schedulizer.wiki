***Note: This page is under construction. It will be updated with the corresponding bugs for each package shortly.***
| Package | Working Version | Latest | Error Msgs |
| --- | --- | --- | --- |
| @material-ui/core | N/A | Deprecated | None: It's Deprecated |
| @material-ui/lab | N/A | Deprecated | None: It's Deprecated |
| @mui/styles | N/A | Deprecated | None: It's Deprecated |
| @hookform/resolvers | 1.3.8 | 4.1.3 | **1.** export 'set' (imported as 't') was not found in 'react-hook-form' (possible exports: Controller, FormProvider, appendErrors, get, transformToNestObject, useController, useFieldArray, useForm, useFormContext, useWatch) [3 times in resolvers.mjs] **2.** Resolver values are incompatible in AddNonTeachingLoadPopover.tsx and AddSectionPopover.tsx ("type 'undefined' is not assignable to type 'string'", "type 'string' is not assignabe to type 'number'") |
| @testing-library/jest-dom | 4.2.4 | 6.6.3 | No errors when the program is compiled and run, but committing and pushing with this package updated causes GitHub tests to fail (see commits 05a12be8f9b8aee20b813f5febf6bf2b090e5a17, a71d86501d441a5769dfefec37dfba09e0f2237e, and 712914c82de03a4d24be55d00b52fe5f3da2b4cd). |
| @types/react | 16.14.62 | 19.0.12 | **1.** Property 'children' does not exist on type 'IntrinsicAttributes & AnimatedProps' [Twice in AnimatedShowAndHide.tsx and once in Spring3DHover.tsx] **2.** TS7031: Binding element 'x' [and 'y' in a separate message] implicitly has an 'any' type. (from line 32 of Spring3DHover.tsx: "onMouseMove={({ clientX: x, clientY: y }) => {") **3.** Type '{ children: Element; }' has no properties in common with type 'IntrinsicAttributes' (in Schedule.tsx and Tabs.tsx) **4.** Property 'defaultProps' does not exist on type 'ForwardRefExoticComponent<Omit<any, "ref"> & RefAttributes<unknown>>' (in makeFC.tsx). **5.** Cannot find namespace 'JSX'. (in makeFC.tsx and utils.ts)|
| @types/react-dom | 18.3.5 | 19.0.4 | TBA |
| @typescript-eslint/parser | 5.62.0 | 8.28.0 | TBA |
| eslint | 8.57.1 | 9.23.0 | TBA |
| eslint-config-prettier | 7.2.0 | 10.1.1 | TBA |
| immer | 9.0.21 | 10.1.1 | TBA |
| material-ui-popup-state | 3.1.1 | 5.3.3 | TBA |
| react | 18.3.1 | 19.0.0 | TBA |
| react-dom | 18.3.1 | 19.0.0 | TBA |
| react-hook-form | 6.15.8 | 7.54.2 | TBA |
| react-router-dom | 5.3.4 | 7.4.0 | TBA |
| runtypes | 6.7.0 | 7.0.4 | TBA |
| typescript | 4.7.4 | 5.8.2 | TBA |
| zustand | 3.4.2 | 5.0.3 | TBA |