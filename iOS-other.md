# Gestion des languages
**File name:** _Localizable.strings_

```
...
"home:title" = "Accueil";
"home:login" = "Connexion";
"home:signup" = "Créer compte";
...
```

**Dependencies**

Add this extension file to use _xxxxx_**.localized()**

[https://github.com/michaelneuf/ThingToKnows/blob/lucas093-iOS/StringExtension.swift](https://github.com/michaelneuf/ThingToKnows/blob/lucas093-iOS/StringExtension.swift)

**Usage in swift:**
```
self.navigationItem.title = "home:title"**.localized()**
```