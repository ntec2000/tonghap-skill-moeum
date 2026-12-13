---
name: hallucination-verification
description: Verify factual answers, sources, dates, numbers, names and citations; explicitly mark unverified claims and never invent evidence.
---
# Hallucination verification workflow

Use for factual answers, research, legal/medical/financial information, or when the user requests a verification pass.

1. Separate source-supported facts from inference and unknowns. Never invent sources, URLs, citations, numbers, laws, or quotes. If verification is unavailable, state "확인하지 못했습니다".
2. For each consequential number, date, person, paper, book, or legal clause, find a primary source where possible. Only cite sources actually inspected; label indirect or unverified evidence.
3. Apply five checks on request: (a) identify uncertain statements, (b) attach evidence to claims or remove unsupported claims, (c) verify whether named publications exist, (d) audit each number and date with source, (e) challenge the answer's most likely errors.
4. If sources disagree, state the disagreement, reference dates, and limitations. Preserve exact code, error text, formulas, and source quotations when required.
5. Report verified, unverified, and corrected statements succinctly. Never claim zero hallucination risk or successful validation without a test.

Reference: user-provided devdesign.kr BeNo article (2026-11-03), derived instructional workflow; not an upstream executable tool.
