
# **Do not edit files in public/ they'll get overwritten and you'll lose all your changes.**


Assets have been moved from public/ to **resources/** and uses webpack for compiling.

css
> app.css -> contains sunlit specific style --> **That's the only file to edit**

> hyper.css -> contains hyper theme code

> icons.css

> vendor -> contains default styling for 3rd party plugins such as datatables, calendar,...

fonts

js
> app.js -> contains sunlit specific js --> **That's the only file to edit**

> bootstrap.js -> unused

> hyper.js -> contains hyper js code

> vendor.js -> concatenated script of big plugins such as jquery, moment,... 

> pages -> contains page specific script

> vendor -> contains code files of smaller plugin such as datatables, quill,...


When making changes to the css or js, you'll need to run
`npm run dev` as a one time thing

If you're working on files and need them to be compiled every time you save you'll need to run
`npm run watch`


# **Do not edit files in public/ they'll get overwritten and you'll lose all your changes.**

