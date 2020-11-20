# Via UPM
If you don't have the `odessa/NETS` scoped registry configured
Open `<project>/Packages/manifest.json`, add scope for `odessa/NETS`, then add the package in the list of dependencies.

We're using the jillejr Unity Json.NET and Unity Json.NET converters. You can find more about the package here [illeJr / Newtonsoft.Json-for-Unity](https://github.com/jilleJr/Newtonsoft.Json-for-Unity)

Should start like this:

```{  
    "scopedRegistries": [
    {
      "name": "Odessa NETS",
      "url": "https://npm.cloudsmith.io/odessa/NETS",
      "scopes": [
        "com.odessa.nets"
      ]
    },
    {
      "name": "Packages from jillejr",
      "url": "https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/",
      "scopes": [
        "jillejr"
      ]
    }
  ],
  "dependencies": {
    "jillejr.newtonsoft.json-for-unity": "12.0.301",
    "jillejr.newtonsoft.json-for-unity.converters": "1.0.0",
    "com.odessa.nets.core": "0.0.2",
    ...
    }
}```