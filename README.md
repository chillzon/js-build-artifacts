# JS Build Artifacts

这个公开仓库保存可独立引用的 JavaScript 构建产物，包括浏览器 bundle、压缩单文件和供用户脚本使用的依赖。目录按 `库名/版本/文件名` 组织，同一个库可以供多个项目使用。

```text
js-build-artifacts/
├── googlevideo/
│   └── 5.2.0/
│       └── googlevideo.min.js
└── youtubei.js/
    └── 18.3.0/
        └── youtubei.min.js
```

## 提交并推送构建产物

1. 将构建好的文件复制到对应库名和版本目录。保留上游许可证和版权声明。
2. 在仓库根目录用 `git status --short` 检查改动，只暂存要交付的构建文件。下面用仓库现有的两个文件举例，更新依赖时替换为实际要提交的路径。
3. 提交并推送到公开仓库。已有使用者仍可从旧提交获取旧文件。

```sh
git status --short
git add -- youtubei.js/18.3.0/youtubei.min.js googlevideo/5.2.0/googlevideo.min.js
git diff --cached --stat
git commit -m "Add versioned JavaScript bundles"
git push origin main
git rev-parse HEAD
```

本仓库的 Git 对象格式为 SHA-1，完整提交 SHA 有 40 位。`git rev-parse HEAD` 输出的是用来固定链接的提交 ID。下面计算的 SHA-256 是文件内容的校验值，写入 `@require` 时会用到。新工作目录使用 `git clone https://github.com/chillzon/js-build-artifacts.git` 获取。

## 生成并验证 jsDelivr 链接

链接格式为 `https://cdn.jsdelivr.net/gh/chillzon/js-build-artifacts@<完整提交SHA>/<库名>/<版本>/<文件名>`。使用完整提交 SHA 可以让链接固定到已推送的文件版本。 [jsDelivr GitHub 用法](https://www.jsdelivr.com/?docs=gh)

下面的命令在仓库根目录运行。它先确认本地 `HEAD` 等于 GitHub 上的 `main`，再从该提交取出文件、下载同一提交的 CDN 文件，并比较两个文件的 SHA-256 和实际字节。全部通过后才输出链接。如果只更新了一个库，把 `for path in` 后面的路径改成该库的新文件即可。

```sh
(
  set -eu
  commit="$(git rev-parse --verify HEAD)"
  remote_ref="$(git ls-remote --exit-code origin refs/heads/main)"
  remote_sha="$(printf '%s\n' "$remote_ref" | awk '{print $1}')"
  if [ "$commit" != "$remote_sha" ]; then
    printf '%s\n' '本地 HEAD 与远程 main 不一致，请先检查并推送目标提交。' >&2
    exit 1
  fi

  tmp="$(mktemp -d)"
  trap 'rm -f "$tmp/committed.js" "$tmp/cdn.js"; rmdir "$tmp"' EXIT
  output=''
  for path in \
    youtubei.js/18.3.0/youtubei.min.js \
    googlevideo/5.2.0/googlevideo.min.js
  do
    url="https://cdn.jsdelivr.net/gh/chillzon/js-build-artifacts@$commit/$path"
    git show "$commit:$path" > "$tmp/committed.js"
    curl --fail --silent --show-error --location --max-time 30 "$url" -o "$tmp/cdn.js"
    expected="$(shasum -a 256 "$tmp/committed.js" | awk '{print $1}')"
    actual="$(shasum -a 256 "$tmp/cdn.js" | awk '{print $1}')"
    if [ "$expected" != "$actual" ] || ! cmp -s "$tmp/committed.js" "$tmp/cdn.js"; then
      printf 'CDN 文件与提交内容不一致：%s\n预期 SHA-256：%s\n实际 SHA-256：%s\n' \
        "$path" "$expected" "$actual" >&2
      exit 1
    fi
    output="$output
CDN: $url
SHA-256: $actual
// @require $url#sha256=$actual"
  done
  printf '%s\n' "$output"
)
```

`CDN` 行可用于直接下载 JS 文件。对于支持此完整性语法的用户脚本管理器，可以使用输出的 `@require` 行加载并校验文件。 [Tampermonkey 完整性校验说明](https://www.tampermonkey.net/documentation.php?q=sri)

如果 jsDelivr 返回 `404`，先在 GitHub 上检查完整提交 SHA 和文件路径（含大小写）。确认文件已经公开后重试同一个链接。

## 已验证的公开文件

以下两份文件固定到提交 `a9d368f9ac290d88c81a31e8ef1c8cba730973ea`。

| 文件 | SHA-256 |
| --- | --- |
| [youtubei.js/18.3.0/youtubei.min.js](https://cdn.jsdelivr.net/gh/chillzon/js-build-artifacts@a9d368f9ac290d88c81a31e8ef1c8cba730973ea/youtubei.js/18.3.0/youtubei.min.js) | `e514fa72e51d41f44db1f91ddbf41185b7f811db96d4ce1faf6911c02be9683e` |
| [googlevideo/5.2.0/googlevideo.min.js](https://cdn.jsdelivr.net/gh/chillzon/js-build-artifacts@a9d368f9ac290d88c81a31e8ef1c8cba730973ea/googlevideo/5.2.0/googlevideo.min.js) | `5c55a3ae5b2846b44d45cf9c5cf5117f9c302413b6d04505de31f705cec17b57` |
