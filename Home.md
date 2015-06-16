# Timple.Tools.TypeScript

Simple collection of tools to generate TypeScript client files for WebApi controllers


## Expose Objects to TypeScript
You can expose POCO objects to TypeScript
`      using (var sw = new StreamWriter(File.Create("test.ts"))) {`
        `TypeScriptTranslator translator = new TypeScriptTranslator(sw);`
        `translator.TranslateType(typeof(MyClass));`
      `}`

This will generate a test.ts file with MyClass Object Fields translated to it, including all its hierarchy