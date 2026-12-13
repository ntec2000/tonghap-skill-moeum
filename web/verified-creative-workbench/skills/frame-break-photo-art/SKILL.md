---
name: frame-break-photo-art
description: Create Pinterest-inspired frame-break / out-of-frame 3D photo art from a user-provided photo while preserving people, animals, poses and background.
---
# Frame Break photo art

Use only when the user requests editing an attached photo into a frame-break / out-of-frame image. The skill is a reusable editing prompt, not an installed image-generation engine.

## Core image-editing instruction (Korean)
첨부한 원본 사진을 활용하여 따뜻한 아이보리 종이 질감 위에 사각형 사진 프레임을 배치하고, 사진 속 실제 인물 또는 사물의 일부가 프레임 바깥으로 자연스럽게 튀어나온 듯한 정교한 3D 아웃오브프레임 포토 아트를 제작하세요. 원본의 인물 수, 얼굴, 표정, 포즈, 헤어스타일, 의상, 반려동물의 생김새, 배경, 계절감과 색상을 최대한 보존하세요. 사진 하단에 실제로 보이는 신발, 다리, 꽃, 풀, 바위, 반려동물 발 등이 프레임 경계를 자연스럽게 넘어오도록 구성하고, 프레임 밖의 요소에만 사실적인 접촉 그림자와 부드러운 입체감을 더하세요. 세련되고 절제된 핀터레스트 감성, 고급 종이 질감, 자연스러운 조명, 깨끗한 여백. 임의의 사람·동물·소품·글자·워터마크는 추가하지 마세요. 얼굴과 손가락·발가락 수, 팔다리 연결, 그림자 방향, 프레임 경계의 자연스러움을 확인하세요.

## Workflow
1. Check that an image was actually provided and the user requests transformation; do not generate from text alone if the task is merely to save this skill.
2. Assess what elements visibly cross the lower/side frame naturally; avoid hallucinating missing legs or paws. If source is cropped, choose visible elements and preserve the crop.
3. Default portrait 3:4 unless user requests another aspect ratio. Keep original photo subject recognizable, with warm ivory textured matte background and restrained realistic shadows.
4. Use an available image editing tool when authorized; this file does not itself enable an external image tool.
5. Verify face/pose/clothes/animal anatomy and realistic intersections. State when visual consistency cannot be guaranteed.
6. Reuse existing travel-collage-poster skill only when the user also asks for torn-paper collage; do not conflate the two distinct styles.
