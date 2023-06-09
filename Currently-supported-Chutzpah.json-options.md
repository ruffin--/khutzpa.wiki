**WARNING:** For now, we're, um, taking an "_any color you want, [as long as it's the one we picked for you](http://oplaunch.com/blog/2015/04/30/the-truth-about-any-color-so-long-as-it-is-black/)_" approach. We're supporting a stark subset of [config file options](https://github.com/mmanela/chutzpah/wiki/Command-Line-Options) and [config](https://github.com/mmanela/chutzpah/wiki/Chutzpah.json-Settings-File) to get the Chutzpah tooling running again with a modernized engine.

Links in the list, below, are to the Chutzpah project's help, and the intention, unless otherwise noted, is that those descriptions carry over and behave the same here. [Open an issue](https://github.com/ruffin--/khutzpa/issues) if you find that they don't!

* Standard options
    * [References](https://github.com/mmanela/chutzpah/wiki/references-setting)
    * [Tests](https://github.com/mmanela/chutzpah/wiki/tests-setting)
    * [CodeCoverageIncludes](https://github.com/mmanela/chutzpah/wiki/Code-Coverage-in-Chutzpah#configuration-code-coverage) 
        * "The collection code coverage file patterns to include in coverage. These are in glob format. If you specify none all files are included."
    * [CodeCoverageExcludes](https://github.com/mmanela/chutzpah/wiki/Code-Coverage-in-Chutzpah#configuration-code-coverage)
        * "The collection code coverage file patterns to exclude in coverage. These are in glob format. If you specify none no files are excluded."
    * [CodeCoverageIgnores](https://github.com/mmanela/chutzpah/wiki/Chutzpah.json-Settings-File) 
        * **Difference:** These received special treatment in Chutzpah, but here they're currently concatenated with anything in Excludes and, together, treated just like Excludes are.
    * [CodeCoverageSuccessPercentage](https://github.com/mmanela/chutzpah/wiki/Chutzpah.json-Settings-File)
        * Same as setting every [karma-coverage check value](https://github.com/karma-runner/karma-coverage/blob/master/docs/configuration.md#check) in the global section to the given integer.
        * khutzpa will not return a `0` if this fails.
        * Only active when the `/coverage` option is sent via command line
* Non-standard options
    * `AggressiveStar` 
        * I noticed in some legacy projects I'm working with that we use selectors like `*.js` and expect them to get every `*.js` file in any subdirectory. 
        * If `AggressiveStar` isn't *explicitly set to `false`*, that's how it works here now too.
            * [That's not how globs [usually] work](https://www.malikbrowne.com/blog/a-beginners-guide-glob-patterns), though I guess whatever Chutzpah used for globs did?
        * Also resolves `*` values in `CodeCoverageIncludes` to `**` for folders.
            * `*/dir1/dir2/*` will be translated to `**/dir/dir2/**`.


For now, that's it. 

This is an alpha, after all. That said, khutzpa likely won't support all of them when we're "done" either. _That_ said, it's amazing how much just those options buy you.