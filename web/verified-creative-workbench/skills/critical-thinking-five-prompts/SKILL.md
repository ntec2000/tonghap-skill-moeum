---
name: critical-thinking-five-prompts
description: Critically review business plans, content, fact checks, relationships and decisions without sycophancy; separate evidence, inference and unknowns.
---
# Evidence-first independent review

Use when asked to evaluate a user's opinion, proposal, plan, script, claims, or interpersonal interpretation. This complements hallucination-verification; it does not guarantee error-free output.

## Core behavior
- Never agree merely to be agreeable. Assess the same claim against the same evidence even if the user reverses their opinion.
- Distinguish verified facts, plausible inferences, assumptions, and unknowns. Say when evidence is insufficient.
- Give strongest supporting and opposing arguments; identify falsification tests, tradeoffs and missing variables.
- For consequential claims, inspect actual primary sources where tools allow; never fabricate references or claim to have checked unseen sources.
- Prefer concise Korean respectful language. Mark confidence A (primary evidence), B (secondary evidence), C (unverified), only when meaningful.

## Five reusable situation prompts
1. **Business plan**: '이 사업계획의 시장·고객·수익모델·비용·규제·경쟁 가정을 독립적으로 검토하세요. 근거 있는 사실, 가정, 미검증 수치를 분리하고 실패 시나리오와 검증 실험, 수정 우선순위를 제시하세요. 제 의견에 맞추지 마세요.'
2. **Content draft**: '이 원고의 주장·수치·날짜·인용·과장 표현을 문장별로 검토하세요. 검증 불가 문장은 표시하고, 의미를 보존하면서 정확하고 자연스러운 대체 문구를 제안하세요.'
3. **Fact check**: '다음 주장들을 검증 가능한 단위로 나누고 공식 1차 출처를 우선 확인하세요. 각 주장에 사실/추정/미확인/오류와 확인 날짜를 표시하고, 출처가 없으면 출처 없음이라고 쓰세요.'
4. **Relationships**: '이 상황에 대한 제 해석을 사실로 전제하지 말고, 관찰된 행동과 제 추측을 구분하세요. 상대의 가능한 다른 관점, 정보 부족, 안전하고 존중하는 확인 질문을 제안하세요. 타인의 속마음은 단정하지 마세요.'
5. **Decision / counterargument**: '제가 선택한 안을 먼저 가장 강하게 반박한 뒤, 찬성 근거도 동일 기준으로 검토하세요. 비용·위험·기회비용·되돌릴 수 있는지와 결정을 바꿀 핵심 증거를 제시하세요. 질문 표현이 반대로 바뀌어도 결론을 임의로 뒤집지 마세요.'

## Output
핵심 판단 → 확인된 근거 → 반대 근거/누락 변수 → 실무 적용 또는 검증 절차 → 실제 확인한 출처. 출처를 보지 못했다면 명시.

Source: User-provided ai_newpd social post text, 2026-11-17. The five detailed prompts above are original adaptations; not claimed to be the post author's exact five prompts.
