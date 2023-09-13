일단 axios를 customize 한 이유는 라이브러리와의 강한 의존성을 덜어내고 좀 더 유연한 설계를 위해 진행했습니다. 

아래 간단한 예제를 통해 사용법에 대해 작성해보겠습니다.

## 사용법 
**http.ts**
```ts
import axios, { AxiosInstance, AxiosRequestConfig, AxiosResponse, InternalAxiosRequestConfig } from 'axios';

class HttpClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create(this.axiosConfig());
    this.requestInterceptors();
    this.responseInterceptors();
  }

  axiosConfig() {
    return {
      baseURL: '',
      headers: {},
    };
  }

  requestInterceptors() {
    return this.client.interceptors.request.use(
      (request: InternalAxiosRequestConfig) => {
        console.log('axios request!!!!');
        return request;
      },
      (error: any) => {
        return Promise.reject(error);
      }
    );
  }

  responseInterceptors() {
    return this.client.interceptors.response.use(
      (response: AxiosResponse) => {
        console.log('axios response!!!!');
        return response;
      },
      (error: any) => {
        return Promise.reject(error);
      }
    );
  }

  responseBody(response: AxiosResponse) {
    return response.data.result;
  }

  async get<R>(url: string, config?: AxiosRequestConfig) {
    return this.client.get<R>(url, config).then(this.responseBody);
  }

  async post<R, D>(url: string, data?: D, config?: AxiosRequestConfig) {
    return this.client.post<R>(url, data, config).then(this.responseBody);
  }

  async put<R, D>(url: string, data?: D, config?: AxiosRequestConfig) {
    return this.client.put<R>(url, data, config).then(this.responseBody);
  }

  async delete<R>(url: string, config?: AxiosRequestConfig) {
    return this.client.delete<R>(url, config).then(this.responseBody);
  }
}

export default new HttpClient();
```

기본적으로 위와 같이 추상화해놓은 http 추상화 레이어단이 존재합니다. 해당 class내에는 axios config , nterceptor ,  get , post , put , delete 메서드가 존재합니다. 
get , post , put , delete에는 메서드마다 Response 데이터 타입과 payload로 들어갈 data의 타입을 지정해줘야합니다. 제네릭으로 들어간 R => Response 타입 , D는 내가 payload 보낼 타입이 됩니다.

**apis**
```ts
import http from '../http';

interface GetPostsResponse {
  userId: number;
  id: number;
  title: string;
  body: string;
}

interface GetPostRepository {
  getPosts: () => Promise<GetPostsResponse>;
}

export const getPostRepository = (): GetPostRepository => {
  return {
    getPosts: async () => await http.get<GetPostsResponse[]>('https://jsonplaceholder.typicode.com/posts'),
  };
};

```
그리고 위와 같이 apis 폴더 내에 도메인별 함수를 만들고 사용하게 됩니다. 호출할때는 http.get<Response 타입>('서버 요청 도메인') 이렇게 함수안에 정의해서 사용할 수 있습니다.

**page**
```tsx
'use client';

import { getPostRepository } from '@/apis/example';
import { useEffect } from 'react';

export default function ExampleAxios() {
  useEffect(() => {
    (async () => {
      const result = await getPostRepository().getPosts();
      console.log('result', result);
    })();
  }, []);

  return <div>axios - example</div>;
}
``` 

page단에서는 위와 같이 정의해놓은 함수를 호출하고 함수에 맞는 메서드를 사용해줍니다. Reponse타입을 잘 정의해줬다면 result안에 있는 값을 잘 추론해서 자동완성으로 사용할 수 있습니다. 

<img width="704" alt="스크린샷 2023-08-27 오후 6 12 46" src="https://github.com/bside-4team/4team-client/assets/76891694/ec3474cf-d7fd-44a3-a67b-39595ca25ddf">


기본적으로 저도 axios를 하나의 class로 interface를 세워놓고 사용해본적이 처음이라 아직 코드레벨에서의 부족한점이 많이 있습니다. 해당 부분의 불필요한 부분이나 개선할점이 있으면 같이 개선해보면 좋을 것 같아요!