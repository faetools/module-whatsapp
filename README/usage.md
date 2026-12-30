Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-whatsapp
```

Then put the bubble into the layout of your pages, with your number, country code included:

```go-html-template
{{ partial "whatsapp/chat-bubble" (dict
	"Number" "+12025550100"
	"Text" (printf "Hi! I was just looking at %s and have a question: " .Permalink)
	"ButtonText" "Ask me"
) }}
```

`Text` can be left out, and the button says "Let me help you" without a `ButtonText`.

Its style goes into the bundle of [module-css-bundler](https://github.com/faetools/module-css-bundler), so each page needs `{{ partial "head/css" . }}` in its head.
