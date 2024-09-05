# 0. github Markdown Code

### 1. Headers (제목): #

#의 개수에 따라 제목의 크기가 결정 #-######(1-6개)

### 2. Lists (목록): -, *, + 

순서가 있는 목록은 1. 2. 3.

### 3. Code Block (코드 블록)

`코드`(한 줄), 여러 줄인 경우는 세 번 작성 후 python 입력

```python
print("Hello")
```

### 4. Emphasis (강조)

기울임: '*' or '_' (예) *기울임*, _기울임_
굵게: '**' or '__' (예) **굵게**, __굵게__
취소선: '~~' (예) ~~취소선~~

### 5. Links (링크)

`[텍스트](URL)` (예) [텍스트](github.com/hana1486)

### 6. Images (이미지)

`![대체 텍스트](이미지 URL)`

(예) [강아지](https://health.chosun.com/site/data/img_dir/2024/02/20/2024022002560_0.jpg)

### 7. Blockquotes (인용문): `>`

> 인용

### 8. Horizontal Rules (수평선): `--- or *** or ___`

---

### 9. Task Lists (체크 리스트): `- [ ] or - [x]`

- [ ] 해야 할 작업
- [x] 완료된 작업

### 10. Tables (표): `| and -`

| 제목 1 | 제목 2 |
|--------|--------|
| 내용 1 | 내용 2 |
| 내용 3 | 내용 4 |

### 11. Comments (주석): `<!-- 주석 -->`

### 12. 특수문자

&copy; : `&copy;`
&deg; : `&deg;`
&times; : `&times;`
&divide; : `&divide;`
&ne; : `&ne;`
&lt; : `&lt;`
&gt; : `&gt;`
&le; : `&le;`
&ge; : `&ge;`

&larr; : `&larr;`
&rarr; : `&rarr;`
&uarr; : `&uarr;`
&darr; : `&darr;`
&harr; : `&harr;`
&crarr; : `&crarr;`

&middot; : `&middot;`
&bull; : `&bull;`
&sup2; : `&sup2;`
&sup3; : `&sup3;`
&frac12; : `&frac12;`
&frac14; : `&frac14;`
&frac34; : `&frac34;`

### 13. Emoji (이모지)

😄 `:smile:`
😀 `:grinning:`
😆 `:laughing:`
😊 `:blush:`
😎 `:sunglasses:`
🤔 `:thinking:`

😉 `:wink:`
😐 `:neutral face:`
😂 `:joy:`
😢 `:cry:`
😭 `:sob:`
😍 `:heart_eyes:`

🐶 `:dog:`
🐕 `:dog2:`
🐱 `:cat:`
🐈 `:cat2:`
🐧 `:penguin:`
🦄 `:unicorn:`

👍 `:+1:`
👏 `:clap:`
👋 `:wave:`
🙌 `:raised_hands:`
👌 `:ok_hand:`
🙏 `:pray:`
✌️  `:v:`

👆 `:point_up2:`
👇 `:point_down:`
👉 `:point_right:`
👈 `:point_left:`

🍎 `:apple:`
🍌 `:banana:`
🍉 `:watermelon:`
🍕 `:pizza:`
🍔 `:hamburger:`
🍟 `:fries:`

🌻 `:sunflower:`
🌹 `:rose:`
🌺 `:hibiscus:`
🔥 `:fire:`
🌊 `:ocean:`
🌈 `:rainbow:`

⚽ `:soccer:`
🏀 `:basketball:`
⚾ `:baseball:`
⛳ `:golf:`
🥊 `:boxing_glove:`

💻 `:computer:`
📱 `:iphone:`
⌚ `:watch:`
📷 `:camera:`
🚗 `:car:`
✈️ `:airplane:`
🚀 `:rocket:`

💡 `:bulb:`
📖 `:book:`
🔒 `:lock:`
🔑 `:key:`
✂️ `:scissors:`
🏆 `:trophy:`

💰 `:moneybag:`
🤑 `:money_mouth_face:`
✨ `:sparkles:`
⚡ `:zap:`
🔔 `:bell:`
⌛ `:hourglass:`
🔍 `:mag:`

🇰🇷 `:kr:`
🇺🇸 `:us:`
🇯🇵 `:jp:`
🇨🇳 `:cn:`
🇫🇷 `:fr:`
🇩🇪 `:de:`

### 14. 링크 안에 이미지 삽입

`[![Alt 텍스트](이미지 URL)](링크 URL)`

[![GitHub Logo](https://github.com/images/logo.png)](https://github.com)

### 15. 링크 주소를 적으면 자동으로 링크 생성

https://github.com/hana1486

### 16. Details (접기 기능)

<details>
  <summary>여기를 클릭하세요</summary>
  숨겨진 내용입니다.
</details>

```
<details>
  <summary>여기를 클릭하세요</summary>
  숨겨진 내용입니다.
</details>
```

### 17. 링크 내부에 강조 사용

[**강조된 링크**](https://github.com/hana1486)

`[**강조된 링크**](https://github.com/hana1486)`

### 18. Mentions: @

'@username'

### 19. Reference Links

이것은 [참조 링크][1]입니다.

[1]: https://github.com "GitHub"

```
이것은 [참조 링크][1]입니다.

[1]: https://github.com "GitHub"
```

### 20. 숫자 범위

숫자를 연속적으로 입력하지 않아도 자동으로 숫자를 매겨줍니다.

1. 
1. 
1.

```
1.
1. 
1. 
```

### 21. 줄바꿈: 공백 2칸 or `<br>` 태그

<br>
<br>
<br>

# 1. Basic

Type
1) int: 정수

10 # 10진수
0b10 # 2진수 bit
0o10 # 8진수 octo
0x10 # 16진수 hexadecimal

