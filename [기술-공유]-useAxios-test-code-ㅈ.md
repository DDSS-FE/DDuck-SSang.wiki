useAxios.test.ts

```tsx
import { renderHook } from '@testing-library/react-hooks';
import { setupServer } from 'msw/node';
import { rest } from 'msw';

import useAxios from './useAxios';

const stubbedStocks = [
  { symbol: 'AAPL', price: 1 },
  { symbol: 'GOOG', price: 2 },
];
const stubbedFetchUrl = 'api/stocksUrl-mocked';

const server = setupServer();
beforeEach(() => server.resetHandlers());
beforeAll(() => server.listen());
afterAll(() => server.close());

describe('useAxios는', () => {
  it('페치 후에 데이터를 반환해야 한다.', async () => {
    server.use(
      rest.get(stubbedFetchUrl, (req, res, ctx) => {
        return res(ctx.json(stubbedStocks));
      })
    );
    const { result, waitForNextUpdate } = renderHook(() =>
      useAxios(stubbedFetchUrl)
    );
    await waitForNextUpdate();

    expect(result.current).toStrictEqual({
      loading: false,
      data: stubbedStocks,
      error: null,
    });
  });
  it('에러를 캐치해야 한다.', async () => {
    server.use(
      rest.get(stubbedFetchUrl, (req, res, ctx) => {
        return res(
          ctx.status(403),
          ctx.json({ errorMessage: 'Stocks not found' })
        );
      })
    );

    const { result, waitForNextUpdate } = renderHook(() =>
      useAxios(stubbedFetchUrl)
    );
    await waitForNextUpdate();
    console.log(result.current);

    expect(result.current).toStrictEqual({
      loading: false,
      data: null,
      error: 'Stocks not found',
    });
  });
});
```

useAxios.tsx

```tsx
import axios from 'axios';
import { useState, useEffect } from 'react';

const axiosConfig = {
  headers: {
    'Content-Type': 'application/json',
    accept: 'text/html; charset=utf-8',
  },
};

interface ReturnType<S> {
  data: S | null;
  loading: boolean;
  error: unknown;
}

function useAxios<S>(url: string): ReturnType<S> {
  const [data, setData] = useState<S | null>(null);
  const [loading, setLoading] = useState<boolean>(true);
  const [error, setError] = useState<unknown>(null);

  const fetchData = async () => {
    try {
      const res = await axios.get(url, axiosConfig);
      if (res.status === 200) {
        setLoading(false);
        setData(res.data);
      } else new Error();
    } catch (e) {
      // check if the error was thrown from axios
      if (axios.isAxiosError(e)) {
        //   // do something
        //   // or just re-throw the error
        //   // ex) throw e;
        setLoading(false);
        setError(e.response ? e.response.data.errorMessage : e.message);
      } else {
        //   // do something else
        //   // or creating a new error
        //   // ex) throw new Error('different error than axios');
        setLoading(false);
        setError('different error');
      }
    }
  };

  useEffect(() => {
    fetchData();
    return () => setLoading(false);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  return { data, loading, error };
}

export default useAxios;
```