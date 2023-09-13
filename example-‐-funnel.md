funnel에 대한 사용방법을 간단하게 정리하겠습니다. 

funnel에 대한 소개는 아래 PR에 있는 Toss Slash 영상을 확인하시고 전체적인 코드의 흐름만 설명하겠습니다.  

먼저 예시 코드를 통해서 살펴보면 아래와 같이 여러 컴포넌트들이 존재하고 useFunnel을 통해서 전체적으로 흩어진 페이지의 흐름을 관리하게 됩니다. 
```jsx
'use client';

import useFunnel from '@/hooks/useFunnel';
import Test1 from './components/test1';
import Test2 from './components/test2';

export default function FunnelExample() {
  const [Funnel, setStep] = useFunnel(['test1', 'test2'], 'test1');

  return (
    <>
      <Funnel>
        <Funnel.Step name="test1">
          <Test1 setStep={() => setStep('test2')} />
        </Funnel.Step>
        <Funnel.Step name="test2">
          <Test2 setStep={() => setStep('test1')} />
        </Funnel.Step>
      </Funnel>
    </>
  );
}

```
위 코드에서 useFunnel 사용 부분 먼저 살펴보면 첫번째는 배열로 우리가 관리할 흐름들이 인자가 들어가게 됩니다. 이때 그 인자는 `<Funnel.Step />`의 name prop이 됩니다. 두번째 인자로는 기본적으로 처음 시작할 name이 들어가게 됩니다. 

useFunnel 내부에는 아래와 같이 구성되어 있습니다. 

```jsx
import { usePathname, useRouter, useSearchParams } from 'next/navigation';
import { Children, ReactNode, isValidElement, useCallback } from 'react';

interface StepProps<T extends string[]> {
  name: T[number];
  children: ReactNode;
}

interface FunnelProps<T extends string[]> {
  steps: T;
  step: T[number];
  children: any;
}

const Step = <T extends string[]>({ children }: StepProps<T>) => {
  return <>{children}</>;
};

const Funnel = <T extends string[]>({ step, children }: FunnelProps<T>) => {
  const validElement = Children.toArray(children).filter(isValidElement);
  const targetElement = validElement.find(child => (child.props as StepProps<T>)?.name === step);

  return <>{targetElement || null}</>;
};

const useFunnel = <T extends string[]>(steps: T, defaultStep: T[number]) => {
  const params = useSearchParams();
  const router = useRouter();
  const pathname = usePathname();

  const setStep = useCallback(
    (step: T[number]) => {
      router.push(`${pathname}?step=${step}`);
    },
    [params]
  );

  const FunnelComponent = Object.assign(
    (props: Omit<FunnelProps<T>, 'step' | 'steps'>) => {
      const step = params.get('step') ?? defaultStep;
      return <Funnel steps={steps} step={step} {...props} />;
    },
    { Step }
  );

  return [FunnelComponent, setStep] as const;
};

export default useFunnel;


```

useFunnel 함수만 확인해보시면 될 것 같은데 코드를 보시면 `setStep`이라는 함수를 통해서 다음 페이지로 이동하게 됩니다. 

추가적으로 궁금한사항 있으시면 말씀해주세요!

📌 참고
[관련 PR](https://github.com/bside-4team/4team-client/pull/25)