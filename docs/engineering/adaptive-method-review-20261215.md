# Adaptive engineering and evaluation review — Udemy-Andorid-Kotlin

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata, not full source/runtime audit.

## Observed baseline
README: projeto de estudo de curso Android/Kotlin, com atribuição acadêmica.

## Method selection and rationale
Aprendizagem orientada a exemplos e pequenas features, testes nativos leves e exploração da interface. Characterization para exercícios existentes; TDD seletivo para regras claras. Comparar versões oficiais apenas se tarefa exigir migração.

## Candidate qualification scenarios
Reproduzir um exercício selecionado, verificar mudança de estado e navegação; diferenciar execução real, emulador e inspeção. Aceitar implementações alternativas coerentes com objetivo didático.

## Boundaries and next evidence
Preservar autoria e material de curso; sem copiar material protegido, forçar atualização ou criar arquitetura de produção para exercício.

## Adaptive lifecycle decision
Before material changes inspect actual code, requirements, tests, decisions and risk. Compare current approach, alternatives (including new ones), hybrid and simplification/no change. Research current primary sources when material; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit capability versus essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test benign and negative controls, distinguish actual evidence from mock, qualify the grader. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN.

## Research leads (recheck at adoption)
- https://developer.android.com/training/testing/fundamentals
- https://agilealliance.org/glossary/tdd/

## Proportional course exercise qualification (NOT_RUN)

Identify one actual lesson, its stated objective and the existing source/Gradle versions before selecting tests. A simple implemented UI exercise can be checked with a fictional input, expected visible outcome and one empty/invalid input if relevant; equivalent implementation and layout are acceptable when the learning goal is preserved. Use native unit or instrumentation checks only where supported, and a device walkthrough when behavior is platform-dependent. Record lesson, revision, environment and observed result; unsupported dependencies are BLOCKED. Do not force migration, add architecture layers or claim an entire course has been tested. [Android testing](https://developer.android.com/training/testing/fundamentals).
