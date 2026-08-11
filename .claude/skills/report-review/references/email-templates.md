# Email draft — house style

Two real examples from the reviewer, kept verbatim as style references. Match the tone and
structure, not the specific words — every real draft should be built from what *this* review
actually found, not copied from these.

Both open with a greeting to the author by name + title (`OOO 선임님,` / `OOO 연구원님,`) and a
one-line self-introduction, and close with `감사합니다.` + `김영석 드림`. Register throughout is
polite-formal (`-습니다`/`-해 주세요`), direct, and unpadded — no hedging, no excessive apology.

## 짧은 형식 (수정이 크게 없는 경우)

Use when there's nothing beyond "go check the comments." Three sentences is normal; don't pad it.

```
장혜령 선임님.

안녕하세요. 김영석입니다.

보고서 검토 완료하였습니다. Minor한 수정 사항은 제가 직접 반영하였으니, 문서 내 메모로 표시한
부분만 확인하여 수정한 후 ELN에 제출 부탁드립니다. 고생하셨습니다.

감사합니다.

김영석 드림
```

## 상세 형식 (수정이 필요한 경우)

Use when the review found enough that it needs laying out, not just pointing at comments. Shape:

1. Greeting + self-introduction (same as short form)
2. Thanks for sharing + a short framing of what the report's main content covers, as 1-2 numbered
   items (drawn from the Objective/Study title, not invented)
3. What needs fixing, grouped by where it applies — only include a group if this review actually
   found something there:
   - Procedure/Method: missing detail, ambiguous steps, buffers/conditions that need spelling out
   - Results: if two distinct things got conflated, ask for them to be split out / organized
   - Sentence-level rewrites: give `기존 문장` then `수정 제안` as a pair, verbatim, so the author
     can just swap it in
   - Conclusion: if Step 2 found the Conclusion doesn't capture what the Results support, say
     specifically what to add
   - Discussion: open questions/trends worth a mechanistic note, if any came up
4. Closing ask: revise and resubmit, a line noting the report is a reference other researchers will
   reproduce from so it should be detailed, and an invitation to discuss by mail or in person if
   they see it differently
5. `감사합니다.` / `김영석 드림`

```
안녕하세요, 희라 연구원님.
김영석 책임입니다.

보고서 공유 감사합니다. 검토하면서 보니 이번 보고서의 주요 내용은 크게 아래 두 가지로 보입니다.

1. EGF 미처리 조건에서의 target degradation 및 downstream signaling inhibition 평가
2. 항체 스크리닝을 위한 downstream signaling inhibition ELISA 분석법 구축

보고서에서도 위 두 내용을 구분하여 결과(Result)와 procedure를 정리해 주시면 좋겠습니다.
또한 downstream signaling inhibition ELISA 구축은 이번에 처음 구축된 분석법이기 때문에, procedure
부분을 조금 더 구체적으로 작성해 주시면 좋겠습니다.
특히 다음 사항들을 추가로 정리 부탁드립니다.

* ERK와 AKT 분석 방법이 현재 protocol상 서로 다른 방식으로 진행되고 있어, 각각 구분하여 procedure 작성
* wash 단계에서 사용한 buffer 종류
* cell lysis buffer가 Western blot과 동일한 buffer를 사용한 것인지 여부

또한 결과 부분에서도 아래 두 항목을 구분하여 정리해 주시면 좋겠습니다.

* Target degradation 결과
* Downstream signaling inhibition 결과

그리고 결과 문장 관련하여 아래 부분은 수정 제안드립니다.
기존 문장
For EGFR downstream signaling inhibition, suppression of p-ERK and p-AKT was difficult to clearly
interpret due to poor band clarity on Western blot; therefore, analysis by ELISA was planned.
수정 제안
For EGFR downstream signaling inhibition, suppression of p-ERK and p-AKT was difficult to clearly
interpret due to poor band clarity on Western blot. Therefore, a high-sensitivity ELISA-based assay
was established to enable more sensitive and quantitative measurement as well as comparative
evaluation of multiple compounds.
또한 cetuximab 병용군에서 p-ERK와 p-AKT signal이 오히려 증가되는 경향이 관찰된 부분은 추후 기전적
고찰이 필요하다는 내용도 결과 또는 discussion에 간략히 추가해 주시면 좋겠습니다.

결론 내용은 아래와 같은 형태로 추가
결론:

* EGF 미처리 조건에서 EGFR 및 EphA2 degradation을 Western blot 분석법을 최적화함
* 다양한 항체를 동시에 비교 평가하기 위한 downstream signaling blockade ELISA 분석법을 구축함
* hSD5 또는 cetuximab 단독 처리 대비 tool compound 처리 시 EphA2 degradation 및 p-ERK, p-AKT
  inhibition 효과를 확인함

Discussion 문장 수정

* 각 tool compound 간 efficacy 차이는 크지 않아 명확한 비교 순위를 결정하기는 어려움. 보다 명확한
  비교를 위해 compound 처리 시간, ELISA 분석 시간, lysate input 양 등의 추가 최적화가 필요

위 내용 반영하여 수정 부탁드립니다.

해당 보고서는 추후 다른 연구원들이 재현 및 참고해야 하는 자료이므로 가능한 한 상세히 작성해 주시면
감사하겠습니다. 또한 제가 전달드린 의견과 다른 생각이 있으시면 메일이나 구두로 편하게 말씀해
주시면 좋겠습니다
감사합니다.

김영석 드림
```
