# Prettier 설치하기

## Setting
- 프로젝트 루트 내에 `.prettierrc`, `.prettierignore` 파일 생성

```json
# .prettierrc

{
  "tabWidth": 2,
  "useTabs": false,
  "singleQuote": false,
  "printWidth": 80
}
```

```
# .prettierignore

# Ignore artifacts:
build
coverage
```

- prettier 설치

```bash
npm install --save-dev --save-exact prettier
``` 

- prettier 적용

```bash
npx prettier . --write
```

## Git hooks

- husky 설치

```bash
npm install --save-dev husky lint-staged
npx husky init
node --eval "fs.writeFileSync('.husky/pre-commit','npx lint-staged\n')"
```

- `package.json`에 다음과 같이 추가

```json
{
  "lint-staged": {
    "**/*": "prettier --write --ignore-unknown"
  }
}
```

### 참고 사이트

- [prettier 공식 문서](https://prettier.io/docs/en/install.html)
- [개인 블로그](https://univdev.page/posts/eslint-prettier-installation/)
