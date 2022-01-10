### Some tips for developing a new feature

- Code with your browser console opened and fix the React warnings / errors.
- Add your new translation strings to en.json (see [Translation Workflow](https://github.com/GrottoCenter/grottocenter-front/wiki/Translation-workflow)).
- Be precise about your component's PropTypes.

### Folder structure

- **actions** ➡️ Redux actions
- **components/admin** ➡️ admin panel
- **components/appli** ➡️ 
- **components/common** ➡️ small, basic, reusable
- **components/homepage** ➡️ homepage only
- **conf** ➡️ configuration files
- **containers** ➡️ ⚠️ old HOC components **deprecated** (use React hook instead of High-Order-Component)
- **features** ➡️ component fully usable, wrapping some graphical components and adding some logic to them (via Hook or Redux for example)
- **helpers**
- **hooks** ➡️ custom Grottocenter's hooks
- **pages** ➡️ complex component displayed as a page in Grottocenter (i.e. the main purpose of an url, taking all the space on the screen)
- **reducers** ➡️ Redux reducers
