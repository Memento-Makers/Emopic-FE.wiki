## ESLint

```json
// .eslintrc.json
{
  "env": {
    "browser": true, // 브라우저 전역 변수 사용
    "es6": true, // ES6 전역 변수와 문법 사용 
    "node": true // Node.js 전역 변수와 문법 사용 
  },
  "parser": "@typescript-eslint/parser", // TypeScript 를 분석하기 위한 parser
  "extends": [
    "eslint:recommended", // ESLint 기본 규칙 사용 
    "plugin:react/recommended", 
    "airbnb", // Airbnb 스타일 가이드 사용
    "plugin:cypress/recommended",
    "plugin:prettier/recommended"
  ],
  "settings": {
    "react": {
      "version": "detect" // React 버전 자동 검사 
    }
  },
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true // JSX 사용 
    },
    "ecmaVersion": "latest", // 최신의 ECMAScript 버전 사용 
    "sourceType": "module" 
  },
  "plugins": [
    "react",
    "react-hooks",
    "@typescript-eslint",
    "prettier",
    "import"
  ],
  "rules": {
    "react-hooks/exhaustive-deps": ["warn"],
    "react/jsx-no-useless-fragment": 0, // React Fragment 자유롭게 사용 
    "import/no-extraneous-dependencies": "warn", // 패키지에 명시되지 않은 종속성 사용 경고 
    "import/order": 0, // module import 순서에 대한 규칙 비활성화 
    "import/prefer-default-export": "off", 
    "import/extensions": 0,
    "import/no-unresolved": 0,
    "arrow-body-style": "error", 
    "prefer-arrow-callback": "off",
    "no-var": "error",
    "no-dupe-keys": "error", // 객체 내 중복 키 사용 금지 
    "react/prop-types": "off", // React 컴포넌트의 prop 유형 검사 비활성화 
    "react/function-component-definition": [ // 함수 컴포넌트 정의의 경우 화살표 함수로 기본 설정
      2,
      {
        "namedComponents": "arrow-function",
        "unnamedComponents": "arrow-function"
      }
    ],
    "@typescript-eslint/no-explicit-any": "error", // any 금지 (수정될 수도 있음)
    "react/jsx-props-no-spreading": "off",
    "react/react-in-jsx-scope": 0, // jsx 사용 시 React import 를 요구하지 않도록 설정 
    "react/prefer-stateless-function": 0, 
    "react/jsx-filename-extension": 0,
    "react/jsx-one-expression-per-line": 0,
    "no-nested-ternary": 0
  },
  "globals": {
    "React": "writable"
  }
}
```