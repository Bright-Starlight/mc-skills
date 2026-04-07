# Common Commands

## Start and inspect

```bash
pinchtab server
pinchtab health
pinchtab instance start
pinchtab instances
```

## Navigate and inspect content

```bash
pinchtab nav https://example.com
pinchtab snap -i -c
pinchtab text
pinchtab find "login button"
```

## Interact with the page

```bash
pinchtab click e5
pinchtab type e7 "hello world"
pinchtab fill "#email" "user@example.com"
pinchtab press Enter
```

## Wait and debug

```bash
pinchtab wait --load networkidle
pinchtab console
pinchtab errors
pinchtab network
```

## Export

```bash
pinchtab screenshot -o page.jpg
pinchtab pdf -o page.pdf
```
