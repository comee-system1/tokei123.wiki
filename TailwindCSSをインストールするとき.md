## TailWind CSSのインストール
npm install tailwindcss@latest postcss@latest autoprefixer@latest

## 設定ファイル（configuration files）の作成
コマンド実行
`npx tailwindcss init -p`
- tailwind.config.js
- postcss.config.js

上記ファイルが作成される

### tailwind.config.jsの編集
```
module.exports = {
  // purge: [],　
  purge: ['./index.html', './src/**/*.{vue,js,ts,jsx,tsx}'],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
}
```
### postcss.config.js
```
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```
たぶんそのままでよい

### Tailwindをプロジェクトに含める

プロジェクトの./src/にindex.cssファイルを作成し下記内容を記述する事で
base、componentsとutilitiesスタイルの元ファイルの内容を置き換えなす。

/src/index.css
```
@tailwind base;
@tailwind components;
@tailwind utilities

```

### CSSファイルのインポート
/src/main.js

```
import router from './router/route.js'
import vuetify from './plugins/vuetify'
import '../index.css' //ここを追記

Vue.config.productionTip = false
```

![image](https://user-images.githubusercontent.com/23257859/161420998-12076cbe-7f0b-4e41-b0b6-2ed6886fac20.png)

### コンパイル
tokei@DESKTOP-VGI8H91:~/develop/100Sogo_WebApl/frontend$ npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch

### 参考
https://reffect.co.jp/vue/vue-js-calendar-from-scratch



