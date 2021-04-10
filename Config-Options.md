## Inline Options
Inline options are specified directly right after the opening fence, in the same line.

    ```[inline options]
    # some code
    ```

It has the format `[language] (key=value)*`.
The first `language` option is necessary, as Prism doesn't auto-detect language.
If missing, a default value from the site configuration file is used,
see [other config options](#other-config-options) for details.
You can find a list of [supported languages](http://prismjs.com/index.html#languages-list) on Prism's official site.

Inline options take precedence over options set in preset. So you can load a preset and override some specific ones.

Note that for the simplicity of parsing, no space is allowed in both keys and values as it's used to seprate key-value pairs.
While it is hardly needed, if in rare cases when you do want it, you can still specify value containing spaces and other special characters using presets.

### Available inline options
| Option | Default value | Meaning |
|:---:|:---:|:---|
| `preset` | None | Load a preset. Presets are always loaded first before other options are applied, regardless of their order. |
| `lineno` | `true` | Whether enable line number. |
| `classes` | Empty | Additional classes applied to the `pre` tag, splited by `,`. |
| `styles` | Empty | Additional styles applied to the `pre` tag, splited by `;`. |
| other | None | Directly passed as a data attribute of the `pre` tag. For example, `line=1-4,7` will be `<pre data-line="1-4,7">`. This way, you can pass arbitrary options to Prism. |

Note: all options can be specified multiple time, but only the last one has an effect, except `classes` and `styles`, whose value are aggregated.

## Presets
Preset allows you to group related options and apply them easily to multiple code blocks.
They are specified in the site config file `_config.yml` as a dictionary, under `prism_plus.presets`.

```yaml
prism_plus:
    presets:
        mypreset:
            lineno: true
            classes: [ command-line ]
            user: username
            host: localhost
            output: 2
        another:
            lineno: false
            start: -5
            classes: [mycodeblock, otherclass]
            styles:
                max-height: 30em
```

Then you can use these predefined presets in your post:

    ```bash preset=mypreset
    echo "Cool!"
    Cool!
    ```

And it will be translated to
```html
<pre class="line-numbers command-line" data-user="username" data-host="localhost" data-output="2">
<code class="language-bash">
echo "Cool!"
Cool!
</code>
</pre>
```

## Customizing Prism
`hexo-prism-plus` renders code blocks during post generation, and will automatically inject Prism js and css with selected plugins to rendered HTML files.
So no hexo theme support is needed. Actually, you should disable your hexo theme's Prism-related options to avoid conflicts.

### Languages
Thanks to server-side rendering, there is no need to include languages in the rendered HTML.

### Plugins
Even though code blocks are already rendered, some plugins still require to be loaded in the page to function. You just need to set what plugins you'd like to use. `hexo-prism-plus` takes care of the rest, and uses special hydration hacks to make them work. 

### Options
The following options in `_config.yaml` are available:
```yaml
prism_plus:
    # the CDN for client-side Prismjs files. Note that do NOT include the version part, that will be automatically set to the matching one used in SSR
    vendor_base_url: https://cdnjs.cloudflare.com/ajax/libs/prism
    # Prism theme name
    theme: prism-coy
    # list of Prism plugins to enable
    plugins:
        - line-numbers
        - normalize-whitespace
```

## Other config options
The following is the default config with all available options. Config options not mentioned
above is explained in comments.

```yaml
prism_plus:
    # Set to false to disable the plugin (both the backtick codeblock and tag plugin)
    enable: true
    # the CDN for client-side Prismjs files. Note that this does NOT include the version part,
    # which will be automatically set to the matching one used in SSR
    vendor_base_url: https://cdnjs.cloudflare.com/ajax/libs/prism
    # Prism theme name
    theme: prism-coy
    # list of Prism plugins to enable
    plugins:
        - line-numbers
        - normalize-whitespace
    # Default language if not specified inline in code blocks
    default_lang: clike
    
    # All available presets
    presets:
        # Default preset if no preset is specified inline
        default:
            lineno: true
            classes:
            styles:
```