yarn 是出现错误：

`
ReferenceError: internalBinding is not defined
    at internal/util/inspect.js:31:15
    at req_ (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:137:5)
    at require (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:110:12)
    at util.js:25:21
    at req_ (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:137:5)
    at require (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:110:12)
    at fs.js:42:21
    at req_ (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:137:5)
    at Object.req [as require] (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/natives/index.js:54:10)
    at Object.<anonymous> (/Users/apple/lin-files/work-files/coding/git-fiels/iview-hsm/node_modules/vinyl-fs/node_modules/graceful-fs/fs.js:1:99)
`

cnpm install natives@1.1.6 