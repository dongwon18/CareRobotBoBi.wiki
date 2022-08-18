## HTML / CSS
- NHN 코딩 컨벤션
- 탭 2칸 (띄어쓰기 X 무조건 탭)
- 빈줄은 1줄만
- [Prettier 설정 airbnb style guide](https://techwell.wooritech.com/docs/tools/prettier/prettier-eslint-airbnb/)
    - [https://overcome-the-limits.tistory.com/4](https://overcome-the-limits.tistory.com/4)
    - [https://kyuhyuk.kr/article/javascript/2021/05/13/ESLint-Prettier-Airbnb-Javascript-Style-Setting](https://kyuhyuk.kr/article/javascript/2021/05/13/ESLint-Prettier-Airbnb-Javascript-Style-Setting)

- [NHN Coding Convention for Markup pdf](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)

## javascript
- [Airbnb 스타일 가이드](https://github.com/tipjs/javascript-style-guide)
- 탭 2칸

## React.js

- Airbnb 스타일 가이드
    - [https://github.com/airbnb/javascript/tree/master/react](https://github.com/airbnb/javascript/tree/master/react)
    - [https://velog.io/@mementomori/Airbnb-ReactJSX-Style-Guide](https://velog.io/@mementomori/Airbnb-ReactJSX-Style-Guide)

## python
- [PEP8](https://wayhome25.github.io/python/2017/05/04/pep8/)
- 들여쓰기 스페이스 4칸
- vscode settings.json에
    
    ```json
    "[python]": {
            "editor.defaultFormatter": "ms-python.python"
        },
    ```
    
    추가하고 저장
    
    `alt+shift+f`로 prettier 동작시키면 `autopep8` 깔아야 한다는 알림이 오는데 이 때 설치하면 잘 동작됨
    
- [예시 참고](https://kongdols-room.tistory.com/18) 
    - 패키지 이름은 짧아야 하고 소문자, _ 사용 불가
    - 모듈 이름은 lower_case 가능
    - 클래스는 PascalCase
    - 타입 변수는 PascalCase
        - covariant, contravariat한 변수는 _co, _contra를 뒤에 붙이기
    - 전역 변수는 모듈 안에서만 사용하기, 함수 이름 작성과 비슷
    - 변수, 함수는 lower_case
    - 인스턴트 메서드 처음은 self
    - 클래스 메서드 처음 독립변수는 cls
    - 독립 변수 이름이 충돌한다면 class_식으로 쓰기 clss 가 아니라
    - 메서드 이름, 인스턴스 변수는 lower_case
        - 서브 클래스는 변수 앞에 __ 붙임 __lower_case
    - 상수는 CAPI_CASE, 모듈 레벨에서 정의

## arduino

- c와 거의 문법이 동일하므로 c의 컨벤션 따라가기

## c
- K&R
- visual studio에서 도구 → 옵션 → 텍스트 편집기 → C/C++ → 서식 → 일반 → 기본 서식 스타일을 Visual Studio에서 Google로 변경
    - 추가로 탭 크기도 변경해야 함(2, 들여쓰기, 공백 삽입으로 통일)

- [예시 코드](https://gist.github.com/davidzchen/9187878#file-sample-google-c-L10)
    - constant 앞에는 k를 붙이고 kPascalCase
    - struct 구성 요소는 lower_case
    - 함수 이름은 PascalCase
    - 지역 변수는 lower_case
    - 줄이 길어서 여러 줄에 쓸 때는 논리 연산자 다음에 \n, 첫 줄에 맞춤
    - if 쓸 때 이전에 return, break, continue 썼으면 그 뒤에 else 쓰지 말것
    - func declare에서 길어질 때는 인자 별로 , 다음에 \n하고 첫 줄에 맞춤, 함수 호출도 동일, 함수 정의도 동일

```c
// Sample file using the Google C++ coding standard.
//
// http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml
//
// General rules:
//   - Indents are two spaces. No tabs should be used anywhere.
//   - Each line must be at most 80 characters long.
//   - Comments can be // or /* but // is most commonly used.
//   - File names should be lower_case.c or lower-case.c
//
// Note: The Google C++ coding standard is a C++ coding standard. There are
// aspects specific to C that the coding standard does not specify, and these
// exceptions are noted below.

#include <stdlib.h>
#include <stdbool.h>

// For macros, use ALL_CAPS separated by underscore:
#define FLAG_FOO 0x0

// If a macro's replacement is not just a literal, enclose it in parentheses:
#define FLAG_BAZ (0x1 << 3)

// For constants, use k followed by PascalCase:
const int kStateFoo = 0;

// Type names should be PascalCase.
// Note: the Google coding standard does not specify how to format a struct
// name that has not been typedef-ed. I am following the lower_case separated
// by underscores format for now but this can be changed later.
typedef struct linked_list LinkedList;

// Enum values can either look like macros:
typedef enum {
  MODE_FOO,
  MODE_BAR,
  MODE_BAZ,
  MODE_QUX
} Mode;

// or they can look like contants:
typedef enum {
  kStateFoo,
  kStateBar,
  kStateBaz,
  kStateQux
} State;

// Names of members of structs are lower_case and separated by underscores:
typedef struct sample {
  int first_field;
  bool second_field;
  Mode mode;
  State state;
  struct sample *next;
} Sample;

// Function names are PascalCase. Opening braces come at the end of the last
// line for the function declaration rather than on the next line.
bool SampleEqual(Sample *self, Sample *other) {
  // Local variables are lower_case and separated by underscores.
  if (self == NULL && other == NULL) {
    return true;
  }

  if (self == NULL || other == NULL) {
    return false;
  }

  // For statements that span multiple lines, break after the logical operator
  // and align each line with the start of the first line.
  if (self->first_field == other->first_field &&
      self->second_field == other->second_field &&
      self->state == other->state &&
      self->mode == other->mode &&
      self->next == other->next) {
    return true;
  }
  // If the previous block ends with areturn (or break or continue), do not
  // follow it with an else.
  return false;
}

// For function declarations that span multiple lines, then align subsequent
// lines with the first parameter.
Sample *SampleNew(int first_field,
                  bool second_field,
                  Mode mode,
                  State state,
                  Sample *next) {
  Sample *sample = (Sample *) malloc(sizeof(*sample));
  if (sample == NULL) {
    return NULL;
  }

  memset(sample, 0, sizeof(sample));
  sample->first_field = first_field;
  sample->second_field = second_field;
  sample->mode = mode;
  sample->state = state;
  sample->next = next;
  return sample;
}

Sample *SampleClone(Sample *sample) {
  if (sample == NULL) {
    return NULL;
  }
  // For function calls that span multiple lines, align each subsequent line.
  return SampleNew(sample->first_field,
                   sample->second_field,
                   sample->mode,
                   sample->state,
                   sample->next);
}

// For function declarations (and function calls) where you cannot fit
// the parameters with the first after the opening parentheses, then align
// the parameters indented four spaces on the next line:
static void SampleDoSomethingWithALongName(
    Sample *sample,
    int parameter_with_a_long_name,
    bool another_parameter,
    int another_parameter) {
  if (sample == NULL) {
    return;
  }

  // else and else if comes after the previous closing brace and not on the
  // next line.
  bool local_variable;
  if (parameter_with_a_long_name == kStateFoo) {
    local_variable = true;
  } else {
    local_variable = false;
  }
  sample->first_parameter += another_parameter;
  sample->second_parameter |= local_variable;
}
```

last modified on 18 Aug, 2022