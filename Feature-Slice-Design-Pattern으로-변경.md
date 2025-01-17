# 문제
기존 코드는 서로 기능간의 의존성이 심하였고, 빠르게 구현을 하려다 보니 코드 복잡성이나 관련 기능들의 대한 응집도도 떨어졌다. 앞으로 지속된 개발과 유지보수성을 위해 기능 단위로 다루는 FSD 아키텍쳐를 도입하였다.

# FSD

FSD는 기능 단위로 모듈을 분리하고, 이를 계층 구조로 구성하는 디자인 패턴이다.

![image](https://github.com/user-attachments/assets/3a493b38-f6e4-4068-986d-c5f0cdfc8c70)

레이어 > 슬라이스 > 세그먼트로 이루어져 있으며 정해진 규칙에 의해 각 레이어, 슬라이스가 참조할 수 있다.
- 각 레이어는 정해진 규칙에 의해서 참조할 수 있다.
- 레이어안의 슬라이스들은 서로 참조할 수 없다.

# 프로젝트 적용
현재 기존 Canvas코드를 NextJS로 이동하게 되면서 같이 적용하고 있는 중이다.

<img width="366" alt="image" src="https://github.com/user-attachments/assets/c6dd2c21-d501-4fa5-bda6-465065ac7a60" />

- entities : 비즈니스 엔티티들을 이루고 있는 폴더이다. 
  - cloud resource, canvas, user ...
- featrues : 전반적인 기능에 대한 구현체를 모아둔 폴더로 사용자와 직접적인 상호작용이 있는 기능들을 모아두려고 한다.
- widgets : 하나의 완전한 독립된 기능을 모아두는 폴더이다. 
  - sidebar, canvas, header
- views : 페이지를 구성하는 폴더
- app : 전역 스타일, 라우터 진입점, 프로바이더 등에 관한 폴더인데 전역 스타일과 react-query와 같은 프로바이더를 배치하려고 한다.
  - 라우팅은 app routing을 사용

## eslint 적용
```
            '@typescript-eslint/consistent-type-imports': [
                'error',
                {
                    prefer: 'type-imports',
                    fixStyle: 'separate-type-imports',
                },
            ],
            //INFO: 공개된 API만 사용하도록 제한
            'no-restricted-imports': [
                'error',
                {
                    patterns: [
                        // Use public API only
                        '@app/**',
                        '@views/*/**',
                        '@widgets/*/**',
                        '@features/*/**',
                        '@entities/*/**',
                        '@shared/*/*/**',

                        '../**/app',
                        '../**/views',
                        '../**/widgets',
                        '../**/features',
                        '../**/entities',
                        '../**/shared',
                    ],
                },
            ],
            'import/order': [
                'error',
                {
                    alphabetize: { order: 'asc', caseInsensitive: true },
                    'newlines-between': 'always',
                    pathGroups: [
                        '@app/**',
                        '@views/**',
                        '@widgets/**',
                        '@features/**',
                        '@entities/**',
                        '@shared/**',
                    ].map((pattern) => ({
                        pattern,
                        group: 'internal',
                        position: 'after',
                    })),
                    pathGroupsExcludedImportTypes: ['builtin'],
                    // 'builtin': Node.js의 내장 모듈 (예: fs, path)
                    // 'external': 외부 라이브러리 (예: react, lodash)
                    // 'internal': 프로젝트 내의 내부 모듈
                    // 'parent': 상위 디렉토리에서 가져오는 모듈
                    // 'sibling': 동일한 디렉토리에서 가져오는 모듈
                    // 'index': 현재 디렉토리의 index 파일
                    groups: [
                        'builtin',
                        'external',
                        'internal',
                        'parent',
                        'sibling',
                        'index',
                    ],
                },
            ],
            'import/no-restricted-paths': [
                'error',
                {
                    zones: [
                        // /views/
                        {
                            target: 'src/views',
                            from: 'src/app',
                        },
                        // Cross import
                        {
                            target: 'src/views/*/**/*',
                            from: 'src/views/*/index.ts',
                        },

                        // widgets
                        {
                            target: 'src/widgets',
                            from: 'src/app',
                        },
                        {
                            target: 'src/widgets',
                            from: 'src/views',
                        },
                        // Cross import
                        {
                            target: 'src/widgets/*/**/*',
                            from: 'src/widgets/*/index.ts',
                        },

                        // features
                        {
                            target: 'src/features',
                            from: 'src/app',
                        },
                        {
                            target: 'src/features',
                            from: 'src/views',
                        },
                        {
                            target: 'src/features',
                            from: 'src/widgets',
                        },
                        // Cross import
                        {
                            target: 'src/features/*/**/*',
                            from: 'src/features/*/index.ts',
                        },

                        // entities
                        {
                            target: 'src/entities',
                            from: 'src/app',
                        },
                        {
                            target: 'src/entities',
                            from: 'src/views',
                        },
                        {
                            target: 'src/entities',
                            from: 'src/widgets',
                        },
                        {
                            target: 'src/entities',
                            from: 'src/features',
                        },
                        // Cross import
                        {
                            target: 'src/entities/*/**/*',
                            from: 'src/entities/*/index.ts',
                        },

                        // shared
                        {
                            target: 'src/shared',
                            from: 'src/app',
                        },
                        {
                            target: 'src/shared',
                            from: 'src/views',
                        },
                        {
                            target: 'src/shared',
                            from: 'src/widgets',
                        },
                        {
                            target: 'src/shared',
                            from: 'src/features',
                        },
                        {
                            target: 'src/shared',
                            from: 'src/entities',
                        },
                    ],
                },
            ],
```

각 계층관의 제한된 참조를 eslint를 통해 검사할 수 있도록 설정하였다. 

# 느낀점
확실히 제한된 참조와 관련 기능, 데이터가 묶여있다보니 명확한 책임과 응집도가 높아졌다고 생각한고 계층간의 확실한 참조 제한이 있기 때문에 데이터 흐름이 명확해진 것 같다.

# 관련 자료
- [FSD](https://feature-sliced.design/kr/docs/get-started/overview)