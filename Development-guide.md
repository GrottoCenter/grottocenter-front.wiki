### Some tips for developing a new feature

- Code with your browser console opened and fix the React warnings / errors.
- Add your new translation strings to en.json (see [Translation Workflow](https://github.com/GrottoCenter/grottocenter-front/wiki/Translation-workflow)).
- Be precise about your component's PropTypes.
- Don't use `// estlint-disable` comment without an excellent reason to do so. Moreover, the reason must be explicitly written in a comment before the rule disabling. ESLint is your friend, not your enemy: don't ignore its warnings 😉 
- Use issues and pull requests templates.

### File examples (⚠️ to be completed)

Here is a list of files following the best practices in Grottocenter. Don't hesitate to copy them for your own features! 

- Reducer ➡️ [NotificationsReducer](https://github.com/GrottoCenter/grottocenter-front/blob/develop/packages/web-app/src/reducers/NotificationsReducer.js) (use Reducer status)


### Folder structure

- **actions** ➡️ Redux actions
- **components/appli** ➡️ complex reusable components, wrapping some graphical components and adding some logic to them (via Hook or Redux for example)
- **components/common** ➡️ small, basic, reusable components
- **conf** ➡️ configuration files
- **containers** ➡️ ⚠️ **deprecated** old HOC components (use React hook instead of High-Order-Component)
- **helpers** ➡️ ⚠️ **deprecated** not really used anymore, prefer hooks instead of helper if you can
- **hooks** ➡️ custom Grottocenter's hooks
- **pages** ➡️ complex component displayed as a page in Grottocenter (i.e. the main purpose of an url, taking all the space on the screen)
- **reducers** ➡️ Redux reducers

### Tools

- IDE (VSCode or Webstorm)
- IDE plugin for prettier and ESLint and React
  - (VSCode) https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode
  - ...
- React Dev Tools web browser extension : https://addons.mozilla.org/fr/firefox/addon/react-devtools/
inspect the app from your browser and understand which React component is used : 
![aide](https://user-images.githubusercontent.com/985903/178616334-d6875dcf-82e2-45ee-be22-73394290481c.png)
- Redux Dev tools web browser extension
- ...