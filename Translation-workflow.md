
# Introduction
If you want to help Grottocenter to be understandable all over the world, you are on the right place!
Grottocenter uses [Transifex](https://www.transifex.com/) for the translation process. 

## Pre-requisites

First, create a [Transifex](https://www.transifex.com/signup) account.
Then, you need to ask a Wikicaves administrator to add you to the [Grottocenter's Transifex](https://www.transifex.com/wikicaves/grottocenter/v3_localisation/).

# Non-developpers

## Help to translate Grottocenter

Once you are registered to Grottocenter's Transifex (see [Pre-requisites section](#pre-requisites)), follow [this link](https://www.transifex.com/wikicaves/grottocenter/translate/#resource/packages-web-app-src-lang-en-json--develop) to translate the "V3_localisation" resource.

You will be asked to choose a translation language. For your language, at the left, you will find all the english expressions used in Grottocenter. You can filter them (ex: display only the "not translated" ones). Click on an expression and, in the middle, you will be able to enter its translation.

## Issue: my translations are not visible on the Grottocenter website, why? 

The translations are pulled by the developers and put online from time to time. Be patient :wink: 

# Developers

First, you need to bee registered to Grottocenter's Transifex (see [Pre-requisites section](#pre-requisites)).

## Add a translatable expression to Transifex

When you are submitting a Pull Request, update the `lang/en.json` file with the new keys you used in your code (use the alphabetical order!). The file will be automatically pulled by Transifex when your Pull Request is merged into develop.

Transifex is linked to Github (see article [here](https://docs.transifex.com/transifex-github-integrations/github-tx-ui)) and push new translation files to the repo automatically when a language has 100% of the strings translated. The settings used are the following ones:

```yaml
filters:
  - filter_type: file
    # all supported i18n types: https://docs.transifex.com/formats
    file_format: KEYVALUEJSON
    source_language: en
    source_file: packages/web-app/src/lang/en.json
    # path expression to translation files, must contain <lang> placeholder
    translation_files_expression: packages/web-app/src/lang/<lang>.json
```

### Placeholders

Transifex allows placeholders in the expressions. This can help you if you want your expression to be dynamic.

Example: 
`"The distance between Paris and Tokyo is 9710 km."`

To make this expression translatable and dynamic, use the following syntax in the JSON file: 
`"The distance between {city1} and {city2} is {distance} km."`

This way, your expression can be used with any cities and distance :confetti_ball: 

## How do I use Transifex in the application?

On the React project, we use [React-intl](https://formatjs.io/docs/react-intl) to handle the translation.
We can use the `formatMessage()` function from the `useIntl` hook

```js
import { useIntl } from 'react-intl';
...
const { formatMessage } = useIntl()
...

const MyComponent = () => (
<p>
    {
    formatMessage({
        id: 'distance.between.cities',
        defaultMessage: `The distance between {city1} and {city2} is {distance} km.`
    }, {
        city1: 'Paris',
        city2: 'Tokyo',
        distance: 9710
    })
}
</p>
);
```
