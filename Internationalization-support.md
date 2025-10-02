We need to go big or go home. 

# Installing 

in package.json
```
"i18next": "^23.7.11",
"i18next-browser-languagedetector": "^7.2.0",
"react-i18next": "^13.5.0"
```

# Setting up the i18n

Create a folder in ```src/i18n``` where you will add the ```language.json``` and ```i18n.tsx``` file.

_example of a i18n.tsx_
```
import i18n from "i18next";
import {initReactI18next} from "react-i18next";
import LanguageDetector from "i18next-browser-languagedetector";

import en from "./en.json";
import ro from "./ro.json";

i18n
    .use(LanguageDetector)
    .use(initReactI18next)
    .init({
        resources: {
            en: {translation: en},
            ro: {translation: ro},
        },
        fallbackLng: "en",
        interpolation: {
            escapeValue: false,
        },
    });

export default i18n;
```
In our case we have 2 languages: Romanian and English

How does a ```language.json``` file look like?
```
{
  "header": {
    "logout": "Logout",
    "confirmLogout": "Are you sure you want to log out?"
  },
  "footer": {
    "copyright": "© 2025 Integra Project UBB. All rights reserved."
  }
}
```

Here its an example with the footer and header. 
In the ```ro.json``` file we have something like:
```
{
  "header": {
    "logout": "Deconectare",
    "confirmLogout": "Esti sigur ca vrei sa te deconectezi?"
  },
  "footer": {
    "copyright": "© 2025 Proiectul Integra UBB. Toate drepturile rezervate."
  }
}
```

As you can see, translating things is not that hard.


# How can I apply the translation in my code?

One needs to import 
```
import {useTranslation} from "react-i18next";
```
and user
```
const {t} = useTranslation();
```

Lets say you want to translate something in ```class A <label>Hello</label>```

One needs to add the class A as a block in the ```language.json``` file and then add the ```"label": "Salut"```. Change only The "translation" between the ```language.json``` files.

In the code you just need to change ```class A <label>t("A.label")</label>``` or ```class A <label>{t("A.label")</label>```. 

And that it is. You are an internationalization enjoyer. 
 
