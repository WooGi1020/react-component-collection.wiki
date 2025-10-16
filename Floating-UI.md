# @floating-ui/react

> 📦 버전: `^0.27.16`  
> 📚 관련 페이지: [공식 문서](https://floating-ui.com/) | [GitHub Repo](https://github.com/WooGi1020/react-component-collection)

---

## 🧭 개요 (Overview)

### 개념
- 툴팁, 드롭다운, 팝오버 등의 떠있는 형태임과 동시에 **특정 트리거에 종속**되어 위치를 구분해야하는 요소들의 위치를 계산하고 렌더링을 제어하기 위한 저수준 포지셔닝 라이브러리

- 기존 CSS 속성인 absolute나 fixed만으로는 복잡한 뷰포트 환경(스크롤, 오버플로우, 부모 요소의 경계 등)을 완벽히 처리하기 어렵고, 사이드이펙트를 활용한 뷰포트 계산은 용도 대비 비용 ⬆️

### 제공하는 기능

- 정교한 위치 계산: offset, flip, shift 등 다양한 미들웨어 기반 포지셔닝 로직 지원

- 플랫폼 독립성: React뿐 아니라 Vanilla JS, Vue 등에서도 사용 가능

- 성능 최적화: autoUpdate()를 통한 viewport 변동 감지 및 재계산 최소화

- UI 프레임워크 친화적: headless 구조라, shadcn/ui나 Radix UI 같은 컴포넌트와 함께 사용하기 용이

### 예시

```tsx
// Custom Popover
import {
  autoUpdate,
  flip,
  shift,
  offset,
  useFloating,
  useClick,
  useDismiss,
  useRole,
  useInteractions,
  type Placement,
} from "@floating-ui/react";
import { useState } from "react";
import { motion, AnimatePresence } from "motion/react";

type TriggerRenderArgs = {
  open: boolean;
  ref: (node: HTMLElement | null) => void;
  props?: React.HTMLProps<HTMLElement>;
};

interface PopoverProps {
  trigger: React.ReactElement | ((args: TriggerRenderArgs) => React.ReactNode);
  children: React.ReactNode;
  placement?: Placement;
  customOffset?: number;
  isOpen?: boolean;
  onOpenChange?: (open: boolean) => void;
}

export default function Popover({
  trigger,
  children,
  placement = "bottom",
  customOffset = 8,
  isOpen: controlledOpen,
  onOpenChange,
}: PopoverProps) {
  const isControlled = controlledOpen !== undefined;
  const [unControlledOpen, setUncontrolledOpen] = useState(false);
  const open = isControlled ? !!controlledOpen : unControlledOpen;

  const setOpen = (next: boolean) => {
    if (isControlled) onOpenChange?.(next);
    else setUncontrolledOpen(next);
  };

  const { x, y, refs, strategy, context } = useFloating({
    open,
    onOpenChange: setOpen,
    placement,
    middleware: [offset(customOffset), flip(), shift()],
    whileElementsMounted: autoUpdate,
  });

  const click = useClick(context, { toggle: true });
  const dismiss = useDismiss(context);
  const role = useRole(context, { role: "dialog" });
  const { getReferenceProps, getFloatingProps } = useInteractions([
    click,
    dismiss,
    role,
  ]);

  const referenceProps = getReferenceProps({
    "aria-haspopup": "dialog",
    "aria-expanded": open,
  });

  return (
    <>
      {typeof trigger === "function" ? (
        trigger({
          open,
          ref: refs.setReference,
          ...referenceProps,
        })
      ) : (
        <span
          ref={refs.setReference}
          style={{ display: "inline-flex" }}
          tabIndex={0}
          role="button"
          {...referenceProps}
        >
          {trigger}
        </span>
      )}

      <AnimatePresence>
        {open && (
          <motion.div
            ref={refs.setFloating}
            style={{
              position: strategy,
              top: y ?? 0,
              left: x ?? 0,
            }}
            {...getFloatingProps()}
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            transition={{ duration: 0.15 }}
          >
            {children}
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}

```

- 위 코드에선 `trigger` 요소를 직접 받아 사용할 수도 있도록 개선

- `ref` 요소 충돌방지를 위한 멀티툴 제공 및 `props` 주입 또한 가능

---

## ⚙️ 설치 (Installation)

```bash
npm install @floating-ui/react
pnpm add @floating-ui/react
```