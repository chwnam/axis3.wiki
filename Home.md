# Axis 3

워드프레스 MU (must-use) 플러그인으로서, 워드프레스 플러그인, 테마 제작에 보다 고도화된 PHP 코드 작성을 보조하기 위한 라이브러리입니다.

## 컨셉
* PSR-1, 2, 4, 그리고 PHP 7.2 이상의 모던 PHP 기능을 적극 활용.
* 워드프레스 MU 플러그인으로서 보다 고도화된 코드 라이브러리 제공.
* 워드프레스에 보다 특화된 M-T-I-V 콤포넌트 개발 기법 제공. 


## 설치
1. 워드프레스의 `wp-content/mu-plugins` 디렉토리가 있는지 확인해 주세요. 없으면 생성해 주세요.
2. `git clone https://github.com/chwnam/axis3.git` 명령으로 코드를 받습니다.
3. `wp-content/mu-plugins/axis3-loader.php` 스크립트를 아래 예제처럼 작성해 주세요.
4. 준비가 끝났습니다. 워드프레스 관리자 > 플러그인 > must-use 항목에 'axis3-loader'가 있는지 확인하세요.

\[코드 예제\]
```php
<?php require_once __DIR__ . '/axis3/axis3.php';
```


## Axis 3를 이용하여 플러그인 개발하기
* [Axis 3의 콤포넌트 개념](Getting_Started/Axis%203의%20콤포넌트%20개념.md)
