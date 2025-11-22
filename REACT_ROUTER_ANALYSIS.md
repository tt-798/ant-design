# React Router 实现分析文档

## 📋 目录

- [概述](#概述)
- [依赖关系](#依赖关系)
- [集成方式](#集成方式)
- [Breadcrumb 组件的路由集成](#breadcrumb-组件的路由集成)
- [Modal 组件的路由集成](#modal-组件的路由集成)
- [框架集成示例](#框架集成示例)
- [最佳实践](#最佳实践)
- [常见模式](#常见模式)
- [反模式](#反模式)
- [集成注意事项](#集成注意事项)

---

## 概述

### 核心发现

**Ant Design 本身并不直接实现 React Router**，而是采用了一种**与路由库解耦**的设计模式。这种设计使得 Ant Design 可以与任何路由解决方案（React Router、Umi、Remix、Next.js 等）无缝集成。

### 设计理念

```
┌──────────────────────────────────────────────────────┐
│                  应用层 (Application)                 │
│                                                       │
│  ┌─────────────────┐         ┌──────────────────┐   │
│  │  React Router   │         │   Ant Design     │   │
│  │  (路由管理)      │◄────────┤   (UI 组件)      │   │
│  └─────────────────┘  集成    └──────────────────┘   │
│                                                       │
└──────────────────────────────────────────────────────┘

集成方式：
- props 传递 (itemRender, routes, params)
- 回调函数 (onClick)
- 自定义渲染 (render props)
```

---

## 依赖关系

### package.json 分析

```json
{
  "devDependencies": {
    "react-router-dom": "^7.9.3"
  }
}
```

**关键点：**
- `react-router-dom` 仅在 **devDependencies** 中
- 用于开发、测试和文档示例
- **不是生产依赖**，用户可以自由选择路由方案

---

## 集成方式

### 1. Breadcrumb 组件的路由集成

Breadcrumb 是 Ant Design 中与路由集成最紧密的组件。

#### 核心特性

```typescript
// components/breadcrumb/Breadcrumb.tsx

export interface BreadcrumbItemType {
  key?: React.Key;
  href?: string;              // 直接链接
  path?: string;              // 路径（会拼接所有前置路径）
  title?: React.ReactNode;
  breadcrumbName?: string;    // @deprecated 使用 title
  menu?: MenuProps;
  className?: string;
  onClick?: React.MouseEventHandler;
  children?: Omit<BreadcrumbItemType, 'children'>[];
}

export interface BreadcrumbProps<T = AnyObject> {
  params?: T;                 // 路由参数（如 :id）
  separator?: React.ReactNode;
  routes?: ItemType[];        // @deprecated 使用 items
  items?: ItemType[];         // 面包屑项配置
  itemRender?: (
    route: ItemType,
    params: T,
    routes: ItemType[],
    paths: string[]
  ) => React.ReactNode;       // 自定义渲染函数
}
```

#### 路径处理逻辑

```typescript
// components/breadcrumb/Breadcrumb.tsx (lines 86-95)

const getPath = <T extends AnyObject = AnyObject>(params: T, path?: string) => {
  if (path === undefined) {
    return path;
  }
  
  // 移除开头的 /
  let mergedPath = (path || '').replace(/^\//, '');
  
  // 替换路径中的参数（如 :id -> 1）
  Object.keys(params).forEach((key) => {
    mergedPath = mergedPath.replace(`:${key}`, params[key]!);
  });
  
  return mergedPath;
};
```

#### 渲染流程

```typescript
// components/breadcrumb/Breadcrumb.tsx (lines 186-238)

// 累积路径
const paths: string[] = [];

crumbs = mergedItems.map((item, index) => {
  const { path, href, ... } = item;
  const mergedPath = getPath(params, path);

  // 路径拼接
  if (mergedPath !== undefined) {
    paths.push(mergedPath);
  }

  // 生成最终 href
  let finalHref = item.href;
  if (paths.length && mergedPath !== undefined) {
    finalHref = `#/${paths.join('/')}`;  // 默认使用 hash 路由
  }

  return (
    <InternalBreadcrumbItem href={finalHref}>
      {mergedItemRender(item, params, routes, paths, finalHref)}
    </InternalBreadcrumbItem>
  );
});
```

---

### 2. 自定义渲染器 (itemRender)

#### useItemRender Hook

```typescript
// components/breadcrumb/useItemRender.tsx

export default function useItemRender(
  prefixCls: string,
  itemRender?: ItemRender
) {
  const mergedItemRender = (item, params, routes, path, href) => {
    // 如果用户提供了自定义渲染器，使用它
    if (itemRender) {
      return itemRender(item, params, routes, path);
    }

    // 默认渲染逻辑
    const name = getBreadcrumbName(item, params);
    return renderItem(prefixCls, item, name, href);
  };

  return mergedItemRender;
}
```

#### 默认渲染器

```typescript
// components/breadcrumb/useItemRender.tsx (lines 27-60)

export function renderItem(
  prefixCls: string,
  item: ItemType,
  children: React.ReactNode,
  href?: string,
) {
  const { className, onClick, ...restItem } = item;

  const passedProps = {
    ...pickAttrs(restItem, { data: true, aria: true }),
    onClick,
  };

  // 有 href 则渲染 <a> 标签
  if (href !== undefined) {
    return (
      <a {...passedProps} className={clsx(`${prefixCls}-link`, className)} href={href}>
        {children}
      </a>
    );
  }

  // 否则渲染 <span>
  return (
    <span {...passedProps} className={clsx(`${prefixCls}-link`, className)}>
      {children}
    </span>
  );
}
```

---

### 3. 与 React Router 集成示例

#### 示例 1: 基本集成（使用 itemRender）

```tsx
// 文档示例：components/breadcrumb/index.en-US.md (lines 96-139)

import { Link } from 'react-router';
import { Breadcrumb } from 'antd';

const items = [
  {
    path: '/index',
    title: 'home',
  },
  {
    path: '/first',
    title: 'first',
    children: [
      {
        path: '/general',
        title: 'General',
      },
    ],
  },
  {
    path: '/second',
    title: 'second',
  },
];

function itemRender(currentRoute, params, items, paths) {
  const isLast = currentRoute?.path === items[items.length - 1]?.path;

  return isLast ? (
    <span>{currentRoute.title}</span>
  ) : (
    // 使用 React Router 的 Link 组件
    <Link to={`/${paths.join('/')}`}>{currentRoute.title}</Link>
  );
}

return <Breadcrumb itemRender={itemRender} items={items} />;
```

**关键点：**
1. 使用 `itemRender` prop 自定义渲染
2. 最后一项渲染为 `<span>`（不可点击）
3. 其他项使用 React Router 的 `<Link>` 组件
4. `paths` 参数包含累积的路径数组

---

#### 示例 2: 参数替换

```tsx
// components/breadcrumb/demo/withParams.tsx

import { Breadcrumb } from 'antd';

const App = () => (
  <Breadcrumb
    items={[
      { title: 'Users' },
      {
        title: ':id',     // 参数占位符
        href: '',
      },
    ]}
    params={{ id: 1 }}  // 传入参数值
  />
);

// 渲染结果：Users / 1
```

**工作原理：**
- `title` 中的 `:id` 会被 `params.id` 替换
- 支持多个参数：`:userId/:postId`

---

#### 示例 3: 嵌套路由（Legacy API）

```tsx
// components/breadcrumb/demo/debug-routes.tsx

const routes = [
  {
    path: '/home',
    breadcrumbName: 'Home',
  },
  {
    path: '/user',
    breadcrumbName: 'User',
    children: [              // 嵌套路由
      {
        path: '/user1',
        breadcrumbName: 'User1',
      },
      {
        path: '/user2',
        breadcrumbName: 'User2',
      },
    ],
  },
];

<Breadcrumb routes={routes} />

// children 会转换为 menu 下拉菜单
```

**注意：**
- `routes` API 已废弃，推荐使用 `items`
- `children` 会自动转换为 `menu` 属性

---

### 4. useItems Hook（路由项转换）

```typescript
// components/breadcrumb/useItems.ts

function route2item(route: ItemType): MergedType {
  const { breadcrumbName, children, ...rest } = route;

  const clone: MergedType = {
    title: breadcrumbName,  // 兼容旧 API
    ...rest,
  };

  // 将 children 转换为 menu
  if (children) {
    clone.menu = {
      items: children.map(({ breadcrumbName: name, ...itemProps }) => ({
        ...itemProps,
        title: name,
      })),
    };
  }

  return clone;
}

export default function useItems(
  items?: ItemType[],
  routes?: ItemType[],
): ItemType[] | null {
  return useMemo(() => {
    if (items) return items;
    if (routes) return routes.map(route2item);  // 转换 legacy routes
    return null;
  }, [items, routes]);
}
```

---

## Modal 组件的路由集成

### 场景：路由变化时销毁模态框

```tsx
// components/modal/demo/confirm-router.md

import { Modal } from 'antd';
import { useEffect } from 'react';
import { useLocation } from 'react-router-dom';

function App() {
  const location = useLocation();

  useEffect(() => {
    // 监听路由变化，销毁所有确认框
    return () => {
      Modal.destroyAll();
    };
  }, [location]);

  return (
    <button onClick={() => {
      Modal.confirm({
        title: 'Confirm',
        content: 'This will be destroyed on route change',
      });
    }}>
      Open Confirm
    </button>
  );
}
```

**使用场景：**
- 用户点击浏览器后退按钮
- 路由跳转时清理未关闭的模态框
- 避免页面切换后残留模态框

---

## 框架集成示例

### 1. Umi 集成（官方推荐）

```tsx
// docs/react/use-with-umi.en-US.md (lines 85-86)

// Umi 的路由基于 react-router@6.3
// 开发者无需关心底层实现

// .umirc.ts 路由配置
export default defineConfig({
  routes: [
    { path: '/', component: 'index', name: 'home' },
    { path: '/products', component: 'products', name: 'products' },
  ],
});

// Layout 组件中使用 Umi hooks
import { useAppData, useLocation } from 'umi';
import { ProLayout } from '@ant-design/pro-components';
import { Link } from 'umi';

export default function Layout() {
  const { clientRoutes } = useAppData();     // 获取路由配置
  const location = useLocation();            // 获取当前位置

  return (
    <ProLayout
      route={clientRoutes[0]}
      location={location}
      menuItemRender={(menuItemProps, defaultDom) => {
        if (menuItemProps.path && location.pathname !== menuItemProps.path) {
          return (
            <Link to={menuItemProps.path}>
              {defaultDom}
            </Link>
          );
        }
        return defaultDom;
      }}
    >
      <Outlet />
    </ProLayout>
  );
}
```

**特点：**
- Umi 封装了 react-router
- 提供配置式路由和约定式路由
- 与 Ant Design Pro 深度集成

---

### 2. Refine 集成

```tsx
// docs/react/use-with-refine.en-US.md (lines 43-59)

import { Create, useForm } from '@refinedev/antd';
import { Form, Input } from 'antd';

export const CategoryCreate = () => {
  const { formProps, saveButtonProps } = useForm();

  return (
    <Create saveButtonProps={saveButtonProps}>
      <Form {...formProps} layout="vertical">
        <Form.Item label="Title" name={['title']} rules={[{ required: true }]}>
          <Input />
        </Form.Item>
      </Form>
    </Create>
  );
};
```

**特点：**
- Refine 是路由无关的元框架
- 支持 React Router、Next.js、Remix
- 提供 `@refinedev/antd` 集成包

---

### 3. 纯 React Router 集成

```tsx
import { BrowserRouter, Routes, Route, useLocation } from 'react-router-dom';
import { Breadcrumb, Layout, Menu } from 'antd';
import { Link } from 'react-router-dom';

// 动态面包屑
function DynamicBreadcrumb() {
  const location = useLocation();
  
  // 根据路径生成面包屑
  const pathSnippets = location.pathname.split('/').filter(i => i);
  
  const breadcrumbItems = pathSnippets.map((snippet, index) => {
    const url = `/${pathSnippets.slice(0, index + 1).join('/')}`;
    return {
      title: <Link to={url}>{snippet}</Link>,
    };
  });

  return <Breadcrumb items={breadcrumbItems} />;
}

// 应用结构
function App() {
  return (
    <BrowserRouter>
      <Layout>
        <Layout.Header>
          <Menu mode="horizontal" />
        </Layout.Header>
        <Layout.Content>
          <DynamicBreadcrumb />
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/products" element={<Products />} />
            <Route path="/products/:id" element={<ProductDetail />} />
          </Routes>
        </Layout.Content>
      </Layout>
    </BrowserRouter>
  );
}
```

---

## 最佳实践

### ✅ 1. 使用 itemRender 进行路由集成

```tsx
// ✅ 推荐
<Breadcrumb
  items={breadcrumbItems}
  itemRender={(route, params, routes, paths) => {
    const isLast = routes[routes.length - 1] === route;
    return isLast ? (
      <span>{route.title}</span>
    ) : (
      <Link to={`/${paths.join('/')}`}>{route.title}</Link>
    );
  }}
/>

// ❌ 不推荐：直接使用 href（无法利用 SPA 优势）
<Breadcrumb
  items={[
    { title: 'Home', href: '/home' },  // 会导致页面刷新
  ]}
/>
```

---

### ✅ 2. 正确处理路由参数

```tsx
// ✅ 推荐：使用 params prop
const BreadcrumbWithParams = () => {
  const { userId } = useParams();  // React Router hook
  
  return (
    <Breadcrumb
      items={[
        { title: 'Users', path: '/users' },
        { title: ':userId', path: '/:userId' },
      ]}
      params={{ userId }}
    />
  );
};

// 渲染结果：Users / 123
```

---

### ✅ 3. 监听路由变化清理副作用

```tsx
// ✅ 推荐：在路由变化时清理模态框
function useRouteCleanup() {
  const location = useLocation();

  useEffect(() => {
    return () => {
      Modal.destroyAll();
      message.destroy();
      notification.destroy();
    };
  }, [location.pathname]);
}
```

---

### ✅ 4. 使用 items API 而非 routes

```tsx
// ✅ 推荐 (>=5.3.0)
<Breadcrumb items={[{ title: 'Home' }]} />

// ❌ 已废弃 (<5.3.0)
<Breadcrumb routes={[{ breadcrumbName: 'Home' }]} />

// ❌ 已废弃
<Breadcrumb>
  <Breadcrumb.Item>Home</Breadcrumb.Item>
</Breadcrumb>
```

---

### ✅ 5. 类型安全的参数处理

```tsx
// ✅ 推荐：定义参数类型
interface RouteParams {
  userId: string;
  postId?: string;
}

const TypedBreadcrumb: React.FC = () => {
  const params = useParams<RouteParams>();
  
  return (
    <Breadcrumb<RouteParams>
      items={items}
      params={params}
      itemRender={(route, params) => {
        // params 有完整的类型提示
        return <span>{params.userId}</span>;
      }}
    />
  );
};
```

---

## 常见模式

### 模式 1: 自动生成面包屑

```tsx
import { useLocation, useMatches } from 'react-router-dom';

// 路由配置（带 meta 信息）
const routes = [
  {
    path: '/',
    handle: { breadcrumb: 'Home' },
    children: [
      {
        path: 'products',
        handle: { breadcrumb: 'Products' },
        children: [
          {
            path: ':id',
            handle: { breadcrumb: (params) => `Product ${params.id}` },
          },
        ],
      },
    ],
  },
];

// 自动生成面包屑
function AutoBreadcrumb() {
  const matches = useMatches();
  const { pathname } = useLocation();

  const items = matches
    .filter(match => match.handle?.breadcrumb)
    .map((match, index, arr) => {
      const breadcrumb = match.handle.breadcrumb;
      const title = typeof breadcrumb === 'function' 
        ? breadcrumb(match.params) 
        : breadcrumb;
      
      return {
        title: index === arr.length - 1 ? title : (
          <Link to={match.pathname}>{title}</Link>
        ),
      };
    });

  return <Breadcrumb items={items} />;
}
```

---

### 模式 2: 面包屑与菜单同步

```tsx
import { Menu, Breadcrumb } from 'antd';
import { useLocation, Link } from 'react-router-dom';

const menuItems = [
  { key: '/', label: 'Home', path: '/' },
  { key: '/products', label: 'Products', path: '/products' },
  { key: '/about', label: 'About', path: '/about' },
];

function SyncedNavigation() {
  const location = useLocation();

  // 根据当前路径查找菜单项
  const findBreadcrumbPath = (path: string) => {
    const segments = path.split('/').filter(Boolean);
    return segments.map((_, index) => {
      const url = '/' + segments.slice(0, index + 1).join('/');
      const item = menuItems.find(m => m.path === url);
      return {
        title: item ? <Link to={url}>{item.label}</Link> : url,
      };
    });
  };

  return (
    <>
      <Menu
        mode="horizontal"
        selectedKeys={[location.pathname]}
        items={menuItems.map(item => ({
          ...item,
          label: <Link to={item.path}>{item.label}</Link>,
        }))}
      />
      <Breadcrumb items={findBreadcrumbPath(location.pathname)} />
    </>
  );
}
```

---

### 模式 3: 权限路由与面包屑

```tsx
import { Navigate } from 'react-router-dom';

interface RouteConfig {
  path: string;
  title: string;
  permission?: string;
  component: React.ComponentType;
}

const routes: RouteConfig[] = [
  { path: '/', title: 'Home', component: Home },
  { path: '/admin', title: 'Admin', permission: 'admin', component: Admin },
];

function ProtectedRoute({ route }: { route: RouteConfig }) {
  const hasPermission = usePermission(route.permission);
  
  if (!hasPermission) {
    return <Navigate to="/" />;
  }
  
  return <route.component />;
}

// 只显示有权限的面包屑
function PermissionBreadcrumb({ routes }: { routes: RouteConfig[] }) {
  const hasPermission = usePermission();
  
  const items = routes
    .filter(route => !route.permission || hasPermission(route.permission))
    .map(route => ({ title: route.title, path: route.path }));
  
  return <Breadcrumb items={items} />;
}
```

---

## 反模式

### ❌ 1. 在组件库中硬编码路由逻辑

```tsx
// ❌ 错误：将路由逻辑硬编码在 Breadcrumb 中
<Breadcrumb>
  <Breadcrumb.Item>
    <a href="/home">Home</a>  {/* 不要使用 <a> 标签 */}
  </Breadcrumb.Item>
</Breadcrumb>

// ✅ 正确：使用 itemRender
<Breadcrumb
  items={[{ title: 'Home', path: '/home' }]}
  itemRender={(route) => <Link to={route.path}>{route.title}</Link>}
/>
```

---

### ❌ 2. 过度依赖全局状态

```tsx
// ❌ 错误：将面包屑存储在全局状态中
const breadcrumbStore = create((set) => ({
  items: [],
  setItems: (items) => set({ items }),
}));

function Page() {
  const setBreadcrumb = breadcrumbStore(state => state.setItems);
  
  useEffect(() => {
    setBreadcrumb([{ title: 'Home' }]);  // 每个页面都要手动设置
  }, []);
}

// ✅ 正确：根据路由自动生成
function Layout() {
  const location = useLocation();
  const items = useMemo(() => generateBreadcrumb(location), [location]);
  
  return <Breadcrumb items={items} />;
}
```

---

### ❌ 3. 混用不同路由库的 API

```tsx
// ❌ 错误：混用 React Router 和 Next.js
import { Link as RouterLink } from 'react-router-dom';
import { Link as NextLink } from 'next/link';

function Breadcrumb() {
  return (
    <>
      <RouterLink to="/a">A</RouterLink>
      <NextLink href="/b">B</NextLink>  {/* 不要混用 */}
    </>
  );
}

// ✅ 正确：统一使用同一路由库
import { Link } from 'react-router-dom';

function Breadcrumb() {
  return (
    <>
      <Link to="/a">A</Link>
      <Link to="/b">B</Link>
    </>
  );
}
```

---

### ❌ 4. 忘记清理模态框

```tsx
// ❌ 错误：路由切换后模态框仍然存在
function Page() {
  const handleClick = () => {
    Modal.confirm({ title: 'Confirm' });
    navigate('/other');  // 模态框不会自动关闭
  };
}

// ✅ 正确：监听路由变化
function App() {
  const location = useLocation();
  
  useEffect(() => {
    Modal.destroyAll();
  }, [location.pathname]);
}
```

---

## 集成注意事项

### ⚠️ 1. 路由模式选择

| 模式 | 实现 | Breadcrumb 行为 | 适用场景 |
|------|------|----------------|----------|
| **Hash Router** | `#/path` | 默认生成 `#/` 前缀的链接 | 静态托管、不支持 history API |
| **Browser Router** | `/path` | 需要自定义 `itemRender` | 现代 SPA、支持 SSR |
| **Memory Router** | 内存中 | 适合测试环境 | 单元测试、非浏览器环境 |

```tsx
// Hash Router（默认行为）
<Breadcrumb items={items} />
// 生成：<a href="#/home">Home</a>

// Browser Router（需要自定义）
<Breadcrumb
  items={items}
  itemRender={(route, params, routes, paths) => (
    <Link to={`/${paths.join('/')}`}>{route.title}</Link>
  )}
/>
// 生成：<Link to="/home">Home</Link>
```

---

### ⚠️ 2. 参数替换规则

```tsx
// 参数替换仅支持 :key 格式
<Breadcrumb
  items={[
    { title: 'User :userId', path: '/users/:userId' },  // ✅
    { title: 'User {userId}', path: '/users/{userId}' }, // ❌ 不支持
    { title: 'User $userId', path: '/users/$userId' },  // ❌ 不支持
  ]}
  params={{ userId: '123' }}
/>
```

---

### ⚠️ 3. 性能优化

```tsx
// ✅ 使用 useMemo 缓存面包屑配置
function OptimizedBreadcrumb() {
  const location = useLocation();
  
  const items = useMemo(() => {
    return generateBreadcrumbItems(location.pathname);
  }, [location.pathname]);  // 仅在路径变化时重新计算

  const itemRender = useCallback((route, params, routes, paths) => {
    const isLast = routes[routes.length - 1] === route;
    return isLast ? (
      <span>{route.title}</span>
    ) : (
      <Link to={`/${paths.join('/')}`}>{route.title}</Link>
    );
  }, []);  // itemRender 函数不应该频繁变化

  return <Breadcrumb items={items} itemRender={itemRender} />;
}
```

---

### ⚠️ 4. SSR 注意事项

```tsx
// 在 SSR 环境中使用 StaticRouter
import { StaticRouter } from 'react-router-dom/server';

function renderOnServer(url: string) {
  return renderToString(
    <StaticRouter location={url}>
      <App />
    </StaticRouter>
  );
}

// 确保 Breadcrumb 在服务端和客户端渲染一致
function SSRSafeBreadcrumb() {
  const location = useLocation();
  
  // ✅ 使用 location 而非 window.location
  const items = useMemo(() => {
    return generateItems(location.pathname);
  }, [location]);

  return <Breadcrumb items={items} />;
}
```

---

### ⚠️ 5. TypeScript 类型支持

```tsx
import type { BreadcrumbProps, BreadcrumbItemType } from 'antd';
import type { RouteObject } from 'react-router-dom';

// 定义类型安全的路由配置
interface AppRoute extends RouteObject {
  breadcrumb?: string | ((params: any) => string);
  children?: AppRoute[];
}

// 类型安全的 Breadcrumb 封装
function TypedBreadcrumb<T extends Record<string, string>>(
  props: BreadcrumbProps<T>
) {
  return <Breadcrumb {...props} />;
}

// 使用
<TypedBreadcrumb<{ userId: string; postId: string }>
  items={items}
  params={params}
  itemRender={(route, params) => {
    // params.userId 和 params.postId 有类型提示
    return <Link to={`/users/${params.userId}/posts/${params.postId}`}>
      {route.title}
    </Link>;
  }}
/>
```

---

### ⚠️ 6. 测试建议

```tsx
import { MemoryRouter } from 'react-router-dom';
import { render } from '@testing-library/react';

// 测试中使用 MemoryRouter
describe('Breadcrumb with Router', () => {
  it('should render correctly', () => {
    const { container } = render(
      <MemoryRouter initialEntries={['/users/123']}>
        <Breadcrumb
          items={[
            { title: 'Users', path: '/users' },
            { title: ':userId', path: '/:userId' },
          ]}
          params={{ userId: '123' }}
        />
      </MemoryRouter>
    );

    expect(container).toMatchSnapshot();
  });
});
```

---

## 总结

### 核心原则

1. **解耦设计**：Ant Design 不依赖特定路由库，通过 props 和回调函数实现集成
2. **灵活集成**：提供 `itemRender`、`params` 等 API 支持各种路由方案
3. **渐进增强**：默认行为适用于简单场景，复杂需求可自定义

### 集成清单

- [ ] 选择合适的路由库（React Router / Umi / Next.js）
- [ ] 使用 `items` API 而非废弃的 `routes`
- [ ] 实现 `itemRender` 自定义链接组件
- [ ] 正确处理路由参数（`params` prop）
- [ ] 监听路由变化清理副作用（Modal、Message）
- [ ] 添加 TypeScript 类型支持
- [ ] 考虑 SSR 兼容性
- [ ] 编写集成测试

### 推荐资源

- [React Router 官方文档](https://reactrouter.com/)
- [Umi 路由指南](https://umijs.org/docs/guides/routes)
- [Ant Design Pro](https://pro.ant.design/)
- [Refine + Ant Design](https://refine.dev/docs/ui-integrations/ant-design/introduction/)

---

## 附录：完整示例

### 完整的 React Router + Ant Design 应用

```tsx
import React, { useEffect, useMemo, useCallback } from 'react';
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useLocation,
  useParams,
  useNavigate,
} from 'react-router-dom';
import { Layout, Menu, Breadcrumb, Modal, Button } from 'antd';
import type { MenuProps, BreadcrumbProps } from 'antd';

// ==================== 路由配置 ====================
interface RouteConfig {
  path: string;
  breadcrumb: string | ((params: any) => string);
  element: React.ReactNode;
}

const routes: RouteConfig[] = [
  { path: '/', breadcrumb: 'Home', element: <HomePage /> },
  { path: '/products', breadcrumb: 'Products', element: <ProductsPage /> },
  { path: '/products/:id', breadcrumb: (params) => `Product ${params.id}`, element: <ProductDetailPage /> },
  { path: '/about', breadcrumb: 'About', element: <AboutPage /> },
];

// ==================== 布局组件 ====================
function AppLayout() {
  const location = useLocation();
  const navigate = useNavigate();

  // 清理副作用
  useEffect(() => {
    return () => {
      Modal.destroyAll();
    };
  }, [location.pathname]);

  // 生成菜单
  const menuItems: MenuProps['items'] = useMemo(() => [
    { key: '/', label: <Link to="/">Home</Link> },
    { key: '/products', label: <Link to="/products">Products</Link> },
    { key: '/about', label: <Link to="/about">About</Link> },
  ], []);

  // 生成面包屑
  const breadcrumbItems = useMemo(() => {
    const pathSegments = location.pathname.split('/').filter(Boolean);
    
    return pathSegments.map((_, index) => {
      const url = '/' + pathSegments.slice(0, index + 1).join('/');
      const route = routes.find(r => r.path === url);
      
      return {
        title: route ? (
          index === pathSegments.length - 1 ? (
            route.breadcrumb
          ) : (
            <Link to={url}>{route.breadcrumb}</Link>
          )
        ) : url,
      };
    });
  }, [location.pathname]);

  return (
    <Layout style={{ minHeight: '100vh' }}>
      <Layout.Header>
        <Menu
          theme="dark"
          mode="horizontal"
          selectedKeys={[location.pathname]}
          items={menuItems}
        />
      </Layout.Header>
      <Layout.Content style={{ padding: '24px' }}>
        <Breadcrumb style={{ marginBottom: 16 }} items={breadcrumbItems} />
        <Routes>
          {routes.map(route => (
            <Route key={route.path} path={route.path} element={route.element} />
          ))}
        </Routes>
      </Layout.Content>
    </Layout>
  );
}

// ==================== 页面组件 ====================
function HomePage() {
  return <h1>Home Page</h1>;
}

function ProductsPage() {
  const navigate = useNavigate();
  
  return (
    <div>
      <h1>Products Page</h1>
      <Button onClick={() => navigate('/products/123')}>
        View Product 123
      </Button>
    </div>
  );
}

function ProductDetailPage() {
  const { id } = useParams<{ id: string }>();
  
  return <h1>Product Detail: {id}</h1>;
}

function AboutPage() {
  const handleOpenModal = () => {
    Modal.confirm({
      title: 'Confirm',
      content: 'This modal will be destroyed when route changes',
    });
  };

  return (
    <div>
      <h1>About Page</h1>
      <Button onClick={handleOpenModal}>Open Modal</Button>
    </div>
  );
}

// ==================== 应用入口 ====================
function App() {
  return (
    <BrowserRouter>
      <AppLayout />
    </BrowserRouter>
  );
}

export default App;
```

---

**文档版本**: 1.0  
**最后更新**: 2025-01  
**基于 Ant Design 版本**: 6.0.0  
**React Router 版本**: 7.9.3

> Submitted by Cursor
