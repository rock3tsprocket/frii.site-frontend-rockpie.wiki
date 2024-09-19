# The official translation guide for frii.site 💬

## Requirements
* Being fluent in English and the other language.
* Basic knowledge of JSON, TypeScript, and GitHub
* An internet connection

## Getting started
### Setting up
Firstly, create a fork of this repo, after that, clone it.

### Registering a new language
Registering a new language is pretty easy, but still requires multiple steps. We will be using the french language for this example
1. Add your language's name in its native languge in `src/locales/+lang.js`, like so: `"fr":"française"` (make sure you have basic knowledge of JSON)
2. Go to `src/lib/translations.ts`, and copy the first item in the "loaders" array.

<details>
<summary>Example</summary>

before: 
```ts
...
	loaders: [
		{
			"locale":"en",
			"key":"common",
			loader: async() => (
				await import("../locales/en.json")
			).default,
		},
		{
			"locale":"fi",
			"key":"common",
			loader: async() => (
				await import("../locales/fi.json")
			).default
		}
	]
...
```

after: 
```ts
...
	loaders: [
		{
			"locale":"en",
			"key":"common",
			loader: async() => (
				await import("../locales/en.json")
			).default,
		},
		{
			"locale":"fi",
			"key":"common",
			loader: async() => (
				await import("../locales/fi.json")
			).default
		},		
		{
			"locale":"fr",
			"key":"common",
			loader: async() => (
				await import("../locales/fr.json")
			).default
		}
	]
...
```

</details>

3. Now copy the `en.json` file in `src/locales`, rename it to your language's ISO-639 code, which is 2 letters long ([list can be found here](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes), specifically the "Set 1" column)

4. Read this guide completely

5. Start translating

## Translation
Here are some frequently asked questions, and answers. Bolded questions are extra important

Q: **_what is the %domain% or %email% in the domain?_** it is a variable name, do NOT rename it, you can move the variable to another part of the text. (e.g: "%domain% succesfully registered", "succesfully registered %domain%")

Q: _I don't know a word, what should I do? _ You could use google translate and use your knowledge of the language to evaluate if the word is correct. If that isn't correct, try DeepL. If that doesn't work, just google "x in language".

Q: _What do I do if I don't understand the technical terms?_ If you have absolutely no choice, it is acceptable to leave them in english. This **only** applies to terms like "vulnerability", **NOT** general terms like "domain"

Q: _How do I know if I did it correctly?_ Imagine yourself as a regular user, would you think the translation was correct?

## How do I submit this?
1. Create a new branch called "translations/(your language)", and push it to **your fork of frii.site**
2. Make a pull request into frii.site


## Rewards
You can get certain rewards for translating frii.site into your language.
make sure you include your frii.site username with in the pull request

| How many people speak it | Reward |
| ------------------------ | ------ |
| less than 5 million      | Added to the contributors |
| 5 million - 50 million   | 1 extra domain |
| 51 million - 99 million  | 2 extra domains |
| 100 million - 500 million| 3 extra domains |
| more than 500 million    | 4 extra domains |