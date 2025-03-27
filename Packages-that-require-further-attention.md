***Note: This page is under construction. It will be updated with the corresponding bugs for each package shortly.***
| Package | Working Version | Latest | Error Msgs |
| --- | --- | --- | --- |
| @material-ui/core | N/A | Deprecated | None: It's Deprecated |
| @material-ui/lab | N/A | Deprecated | None: It's Deprecated |
| @mui/styles | N/A | Deprecated | None: It's Deprecated |
| @hookform/resolvers | 1.3.8 | 4.1.3 | <ol><li>"export 'set' (imported as 't') was not found in 'react-hook-form' (possible exports: Controller, FormProvider, appendErrors, get, transformToNestObject, useController, useFieldArray, useForm, useFormContext, useWatch)" (3 times in resolvers.mjs) </li><li>"Resolver values are incompatible in AddNonTeachingLoadPopover.tsx and AddSectionPopover.tsx ("type 'undefined' is not assignable to type 'string'", "type 'string' is not assignabe to type 'number'")"</li></ol> |
| @testing-library/jest-dom | 4.2.4 | 6.6.3 | No errors when the program is compiled and run, but committing and pushing with this package updated causes GitHub tests to fail (see commits 05a12be8f9b8aee20b813f5febf6bf2b090e5a17, a71d86501d441a5769dfefec37dfba09e0f2237e, and 712914c82de03a4d24be55d00b52fe5f3da2b4cd). |
| @types/react | 16.14.62 | 19.0.12 | <ol><li> "Property 'children' does not exist on type 'IntrinsicAttributes & AnimatedProps'" (Twice in AnimatedShowAndHide.tsx and once in Spring3DHover.tsx) </li><li> "TS7031: Binding element 'x' [and 'y' in a separate message] implicitly has an 'any' type." (from line 32 of Spring3DHover.tsx: "onMouseMove={({ clientX: x, clientY: y }) => {") </li><li> "Type '{ children: Element; }' has no properties in common with type 'IntrinsicAttributes'' (in Schedule.tsx and Tabs.tsx) </li><li> "Property 'defaultProps' does not exist on type 'ForwardRefExoticComponent<Omit<any, "ref"> & RefAttributes<unknown>>'" (in makeFC.tsx). </li><li> "Cannot find namespace 'JSX'. (in makeFC.tsx and utils.ts)"</li></ol>|
| @types/react-dom | 18.3.5 | 19.0.4 | "Property 'render' does not exist on type 'typeof import("C:/Users/Noelle Haviland/course-schedulizer/client-course-schedulizer/node_modules/.pnpm/@types+react-dom@19.0.4_@types+react@16.14.63/node_modules/@types/react-dom/index")'" i.e. one module is missing (fixable?) |
| @typescript-eslint/parser | 5.62.0 | 8.28.0 | This one seems to work now, actually. Further verification is requried. |
| eslint | 8.57.1 | 9.23.0 | "Error: Child compilation failed: [eslint] Invalid Options:<ul><li>Unknown options: extensions, resolvePluginsRelativeTo</li><li>'extensions' has been removed.</li><li>'resolvePluginsRelativeTo' has been removed.</li><li>child-compiler.js:174 [client-course-schedulizer]/[html-webpack-plugin@5.6.0_webpack@5.93.0]/[html-webpack-plugin]/lib/child-compiler.js:174:18</li><li>Compiler.js:625 finalCallback [client-course-schedulizer]/[webpack@5.93.0]/[webpack]/lib/Compiler.js:625:5</li><li>Compiler.js:660  [client-course-schedulizer]/[webpack@5.93.0]/[webpack]/lib/Compiler.js:660:11</li><li>Compiler.js:1349 [client-course-schedulizer]/[webpack@5.93.0]/[webpack]/lib/Compiler.js:1349:17</li><li>task_queues:95 process.processTicksAndRejections node:internal/process/task_queues:95:5"</li></ol> |
| eslint-config-prettier | 7.2.0 | 10.1.1 | "[eslint] Package subpath './@typescript-eslint' is not defined by "exports" in C:\Users\Noelle Haviland\course-schedulizer\client-course-schedulizer\node_modules\eslint-config-prettier\package.json
Referenced from: C:\Users\Noelle Haviland\course-schedulizer\client-course-schedulizer\.eslintrc.js" |
| immer | 9.0.21 | 10.1.1 |  |
| material-ui-popup-state | 3.1.1 | 5.3.3 |  |
| react | 18.3.1 | 19.0.0 |  |
| react-dom | 18.3.1 | 19.0.0 |  |
| react-hook-form | 6.15.8 | 7.54.2 |  |
| react-router-dom | 5.3.4 | 7.4.0 |  |
| runtypes | 6.7.0 | 7.0.4 |  |
| typescript | 4.7.4 | 5.8.2 |  |
| zustand | 3.4.2 | 5.0.3 |  |

The majority of errors seem to stem from **missing (moved?) modules**. We might want to switch back to the old eslint even though the one we have now is more recent because the old one is a major version that is still supported and the newer one is no longer supported.