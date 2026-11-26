# GPX轨迹合并工具 - 开发计划

> 项目名称：GPX Merger（暂定）
> 开发周期：2周（MVP）
> 开始日期：待定

---

## 一、项目概览

### 1.1 项目目标

**MVP目标**：
- 实现GPX文件合并核心功能
- 提供极简的用户体验
- 验证产品需求真实性

**成功标准**：
- ✅ 核心流程可用：上传 → 合并 → 下载
- ✅ 处理速度：10个文件 < 5秒
- ✅ 错误处理：友好的错误提示
- ✅ 上线后获得10+真实用户反馈

---

### 1.2 技术栈

| 类别 | 技术 | 版本 | 说明 |
|------|------|------|------|
| **框架** | React | 18.x | 前端框架 |
| **构建** | Vite | 5.x | 构建工具 |
| **语言** | TypeScript | 5.x | 类型安全 |
| **样式** | Tailwind CSS | 3.x | 样式框架 |
| **UI组件** | Ant Design | 5.x | 组件库 |
| **状态管理** | Zustand | 4.x | 轻量状态管理 |
| **GPX解析** | @gpx-parser/core | latest | GPX解析 |
| **文件处理** | file-saver | 2.x | 文件下载 |
| **拖拽上传** | react-dropzone | 14.x | 文件上传 |

---

## 二、MVP功能范围

### 2.1 核心功能（P0）

```
用户流程：
┌─────────────┐
│  上传文件   │ ← 拖拽或点击上传
└─────────────┘
       ↓
┌─────────────┐
│  文件预览   │ ← 显示文件列表和基本信息
└─────────────┘
       ↓
┌─────────────┐
│  一键合并   │ ← 点击合并按钮
└─────────────┘
       ↓
┌─────────────┐
│  下载结果   │ ← 下载合并后的GPX文件
└─────────────┘
```

**功能清单**：
1. **文件上传**
   - 支持拖拽上传
   - 支持点击选择文件
   - 支持多文件上传
   - 文件类型验证（.gpx）

2. **文件预览**
   - 显示文件列表
   - 显示文件名、大小
   - 显示轨迹点数量
   - 支持删除单个文件

3. **轨迹合并**
   - 解析GPX文件
   - 提取所有轨迹点
   - 按时间戳排序
   - 生成新的GPX文件

4. **文件下载**
   - 提供下载按钮
   - 自动命名（gpx-merged-时间戳.gpx）
   - 下载合并后的文件

5. **错误处理**
   - 文件格式错误提示
   - 文件损坏提示
   - 合并失败提示
   - 友好的错误信息

---

### 2.2 暂不包含（后续迭代）

- ❌ 轨迹地图可视化
- ❌ 多格式支持（KML、TCX）
- ❌ 高级合并选项
- ❌ 用户账号系统
- ❌ 历史记录

---

## 三、开发任务拆解

### Sprint 1：基础功能（第1周）

#### Day 1-2：项目初始化

**任务清单**：
- [ ] 创建GitHub仓库
- [ ] 初始化Vite + React + TypeScript项目
- [ ] 配置Tailwind CSS
- [ ] 安装依赖包
- [ ] 配置ESLint + Prettier
- [ ] 创建基础目录结构

**目录结构**：
```
gpx-merger/
├── src/
│   ├── components/        # 组件
│   │   ├── FileUpload/    # 文件上传组件
│   │   ├── FileList/      # 文件列表组件
│   │   ├── MergeButton/   # 合并按钮组件
│   │   └── DownloadBtn/   # 下载按钮组件
│   ├── hooks/             # 自定义Hooks
│   ├── utils/             # 工具函数
│   │   ├── gpxParser.ts   # GPX解析
│   │   ├── gpxMerger.ts   # GPX合并
│   │   └── gpxGenerator.ts # GPX生成
│   ├── store/             # 状态管理
│   ├── types/             # 类型定义
│   ├── App.tsx            # 主应用
│   └── main.tsx           # 入口文件
├── public/                # 静态资源
├── index.html             # HTML模板
├── package.json           # 依赖配置
├── tsconfig.json          # TS配置
├── tailwind.config.js     # Tailwind配置
└── vite.config.ts         # Vite配置
```

**预估工时**：4小时

---

#### Day 3-4：文件上传组件

**任务清单**：
- [ ] 实现拖拽上传区域
- [ ] 实现点击选择文件
- [ ] 文件类型验证（只接受.gpx）
- [ ] 文件大小限制（单文件<10MB）
- [ ] 上传状态显示
- [ ] 样式美化

**技术要点**：
```typescript
// 使用react-dropzone
import { useDropzone } from 'react-dropzone';

const FileUpload = () => {
  const { getRootProps, getInputProps } = useDropzone({
    accept: {
      'application/gpx+xml': ['.gpx'],
      'text/xml': ['.gpx']
    },
    maxSize: 10 * 1024 * 1024, // 10MB
    onDrop: handleFileDrop
  });

  return (
    <div {...getRootProps()}>
      <input {...getInputProps()} />
      <p>拖拽GPX文件到这里，或点击选择文件</p>
    </div>
  );
};
```

**预估工时**：8小时

---

#### Day 5-7：GPX解析与合并

**任务清单**：
- [ ] 集成GPX解析库
- [ ] 实现GPX文件解析
- [ ] 提取轨迹点数据
- [ ] 实现轨迹点合并逻辑
- [ ] 按时间戳排序
- [ ] 生成新的GPX文件
- [ ] 单元测试

**核心代码结构**：

```typescript
// types/gpx.ts
export interface TrackPoint {
  lat: number;
  lon: number;
  elevation?: number;
  time?: Date;
}

export interface TrackSegment {
  points: TrackPoint[];
}

export interface GPXData {
  name: string;
  segments: TrackSegment[];
}

// utils/gpxParser.ts
export async function parseGPX(file: File): Promise<GPXData> {
  const text = await file.text();
  // 使用gpx-parser解析
  const parsed = await parse(text);
  return transformToGPXData(parsed);
}

// utils/gpxMerger.ts
export function mergeGPXFiles(files: GPXData[]): GPXData {
  // 1. 提取所有轨迹点
  const allPoints = files.flatMap(f => 
    f.segments.flatMap(s => s.points)
  );
  
  // 2. 按时间排序
  allPoints.sort((a, b) => {
    if (!a.time || !b.time) return 0;
    return a.time.getTime() - b.time.getTime();
  });
  
  // 3. 生成新的GPX数据
  return {
    name: 'Merged Track',
    segments: [{ points: allPoints }]
  };
}

// utils/gpxGenerator.ts
export function generateGPX(data: GPXData): string {
  // 生成GPX XML字符串
  return `<?xml version="1.0" encoding="UTF-8"?>
<gpx version="1.1">
  <trk>
    <name>${data.name}</name>
    <trkseg>
      ${data.segments[0].points.map(p => `
        <trkpt lat="${p.lat}" lon="${p.lon}">
          ${p.elevation ? `<ele>${p.elevation}</ele>` : ''}
          ${p.time ? `<time>${p.time.toISOString()}</time>` : ''}
        </trkpt>
      `).join('')}
    </trkseg>
  </trk>
</gpx>`;
}
```

**预估工时**：12小时

---

### Sprint 2：完善与测试（第2周）

#### Day 8-9：文件下载与错误处理

**任务清单**：
- [ ] 实现文件下载功能
- [ ] 错误边界组件
- [ ] 文件格式错误提示
- [ ] 合并失败提示
- [ ] 加载状态显示
- [ ] 进度提示

**技术要点**：
```typescript
// 使用file-saver
import { saveAs } from 'file-saver';

function downloadGPX(gpxContent: string) {
  const blob = new Blob([gpxContent], { 
    type: 'application/gpx+xml' 
  });
  const filename = `gpx-merged-${Date.now()}.gpx`;
  saveAs(blob, filename);
}
```

**预估工时**：8小时

---

#### Day 10-11：UI优化

**任务清单**：
- [ ] 整体布局设计
- [ ] 响应式适配
- [ ] 交互动画
- [ ] 空状态设计
- [ ] 成功状态设计
- [ ] 样式细节优化

**UI设计要点**：
- 简洁现代的设计风格
- 清晰的操作引导
- 友好的状态反馈
- 移动端适配

**预估工时**：10小时

---

#### Day 12-14：测试与部署

**任务清单**：
- [ ] 功能测试
- [ ] 边界情况测试
- [ ] 性能测试
- [ ] 浏览器兼容测试
- [ ] 配置Vercel部署
- [ ] 域名配置（可选）
- [ ] 上线发布

**测试用例**：
```
1. 正常流程测试
   - 上传单个GPX文件 → 合并 → 下载
   - 上传多个GPX文件 → 合并 → 下载

2. 边界情况测试
   - 上传空文件
   - 上传损坏的GPX文件
   - 上传非GPX文件
   - 上传超大文件（>10MB）

3. 性能测试
   - 上传10个文件，每个1000个轨迹点
   - 测试合并速度（应<5秒）

4. 兼容性测试
   - Chrome、Firefox、Safari、Edge
   - 移动端浏览器
```

**部署步骤**：
```bash
# 1. 构建生产版本
npm run build

# 2. 部署到Vercel
npx vercel --prod

# 或使用Netlify
npx netlify deploy --prod
```

**预估工时**：10小时

---

## 四、技术实现细节

### 4.1 状态管理

使用Zustand管理应用状态：

```typescript
// store/useStore.ts
import { create } from 'zustand';

interface AppState {
  files: File[];
  gpxDataList: GPXData[];
  mergedGPX: GPXData | null;
  status: 'idle' | 'uploading' | 'merging' | 'success' | 'error';
  error: string | null;
  
  addFiles: (files: File[]) => void;
  removeFile: (index: number) => void;
  mergeFiles: () => Promise<void>;
  reset: () => void;
}

export const useStore = create<AppState>((set, get) => ({
  files: [],
  gpxDataList: [],
  mergedGPX: null,
  status: 'idle',
  error: null,
  
  addFiles: (files) => {
    set(state => ({
      files: [...state.files, ...files],
      status: 'uploading'
    }));
  },
  
  removeFile: (index) => {
    set(state => ({
      files: state.files.filter((_, i) => i !== index)
    }));
  },
  
  mergeFiles: async () => {
    try {
      set({ status: 'merging', error: null });
      
      // 解析所有文件
      const gpxDataList = await Promise.all(
        get().files.map(parseGPX)
      );
      
      // 合并
      const merged = mergeGPXFiles(gpxDataList);
      
      set({ 
        mergedGPX: merged, 
        status: 'success' 
      });
    } catch (error) {
      set({ 
        status: 'error', 
        error: error.message 
      });
    }
  },
  
  reset: () => {
    set({
      files: [],
      gpxDataList: [],
      mergedGPX: null,
      status: 'idle',
      error: null
    });
  }
}));
```

---

### 4.2 性能优化

**大文件处理优化**：

```typescript
// 使用Web Worker处理大文件
// workers/gpxWorker.ts
self.onmessage = async (e) => {
  const { files } = e.data;
  
  try {
    const results = await Promise.all(
      files.map(parseGPX)
    );
    const merged = mergeGPXFiles(results);
    
    self.postMessage({ 
      type: 'success', 
      data: merged 
    });
  } catch (error) {
    self.postMessage({ 
      type: 'error', 
      error: error.message 
    });
  }
};

// 主线程使用
const worker = new Worker('workers/gpxWorker.ts');
worker.postMessage({ files });
worker.onmessage = (e) => {
  if (e.data.type === 'success') {
    // 处理结果
  }
};
```

---

### 4.3 错误处理

**错误类型定义**：

```typescript
enum ErrorCode {
  INVALID_FORMAT = 'INVALID_FORMAT',
  FILE_TOO_LARGE = 'FILE_TOO_LARGE',
  PARSE_ERROR = 'PARSE_ERROR',
  MERGE_ERROR = 'MERGE_ERROR'
}

interface AppError {
  code: ErrorCode;
  message: string;
  detail?: string;
}

// 错误提示映射
const errorMessages: Record<ErrorCode, string> = {
  [ErrorCode.INVALID_FORMAT]: '文件格式不正确，请上传GPX文件',
  [ErrorCode.FILE_TOO_LARGE]: '文件过大，请上传小于10MB的文件',
  [ErrorCode.PARSE_ERROR]: '文件解析失败，请检查文件是否损坏',
  [ErrorCode.MERGE_ERROR]: '合并失败，请重试'
};
```

---

## 五、测试计划

### 5.1 单元测试

使用Vitest进行单元测试：

```typescript
// utils/gpxMerger.test.ts
import { describe, it, expect } from 'vitest';
import { mergeGPXFiles } from './gpxMerger';

describe('mergeGPXFiles', () => {
  it('should merge multiple GPX files', () => {
    const files = [
      { name: 'file1', segments: [{ points: [{ lat: 1, lon: 1 }] }] },
      { name: 'file2', segments: [{ points: [{ lat: 2, lon: 2 }] }] }
    ];
    
    const result = mergeGPXFiles(files);
    
    expect(result.segments[0].points).toHaveLength(2);
  });
  
  it('should sort points by time', () => {
    // 测试时间排序
  });
});
```

---

### 5.2 集成测试

使用Playwright进行E2E测试：

```typescript
// e2e/merge.spec.ts
import { test, expect } from '@playwright/test';

test('merge GPX files', async ({ page }) => {
  await page.goto('/');
  
  // 上传文件
  await page.setInputFiles('input[type="file"]', [
    'test-files/track1.gpx',
    'test-files/track2.gpx'
  ]);
  
  // 点击合并
  await page.click('button:has-text("合并")');
  
  // 等待成功
  await expect(page.locator('.success-message')).toBeVisible();
  
  // 下载文件
  const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.click('button:has-text("下载")')
  ]);
  
  expect(download.suggestedFilename()).toMatch(/gpx-merged-.*\.gpx/);
});
```

---

## 六、部署与发布

### 6.1 部署配置

**Vercel配置**：

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

**环境变量**：
```
# .env.production
VITE_APP_NAME=GPX Merger
VITE_APP_VERSION=1.0.0
```

---

### 6.2 发布清单

**发布前检查**：
- [ ] 所有测试通过
- [ ] 构建成功
- [ ] 性能达标
- [ ] 浏览器兼容测试通过
- [ ] 错误处理完善
- [ ] UI/UX优化完成

**发布步骤**：
1. 更新版本号
2. 构建生产版本
3. 部署到Vercel
4. 验证线上功能
5. 发布公告

---

## 七、后续迭代计划

### Phase 2：功能增强（第3-4周）

**新增功能**：
- 轨迹地图可视化（Leaflet）
- 合并选项（排序方式、去重）
- 多格式支持（KML、TCX）
- 批量处理优化

---

### Phase 3：体验优化（第5-6周）

**优化内容**：
- 轨迹统计信息
- 使用引导
- 历史记录
- 分享功能
- 暗黑模式

---

## 八、开发规范

### 8.1 Git提交规范

```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 重构
test: 测试相关
chore: 构建/工具相关
```

示例：
```
feat: 实现GPX文件合并功能
fix: 修复文件上传时的类型验证问题
docs: 更新README使用说明
```

---

### 8.2 代码规范

- 使用ESLint + Prettier
- 遵循Airbnb风格指南
- 组件使用函数式组件
- 使用TypeScript类型注解
- 变量命名清晰语义化

---

### 8.3 组件开发规范

```typescript
// 组件结构示例
interface FileUploadProps {
  onFilesAdded: (files: File[]) => void;
  maxFileSize?: number;
}

export const FileUpload: React.FC<FileUploadProps> = ({
  onFilesAdded,
  maxFileSize = 10 * 1024 * 1024
}) => {
  // Hooks
  const { getRootProps, getInputProps } = useDropzone({...});
  
  // Handlers
  const handleDrop = useCallback((files: File[]) => {
    // 处理逻辑
  }, []);
  
  // Render
  return (
    <div {...getRootProps()}>
      {/* JSX */}
    </div>
  );
};
```

---

## 九、资源与参考

### 9.1 技术文档

- [React官方文档](https://react.dev/)
- [Vite官方文档](https://vitejs.dev/)
- [Tailwind CSS文档](https://tailwindcss.com/)
- [Zustand文档](https://github.com/pmndrs/zustand)

### 9.2 GPX相关

- [GPX 1.1规范](https://www.topografix.com/GPX/1/1/)
- [gpx-parser库](https://github.com/lucafaggianelli/gpx-parser)

### 9.3 设计参考

- [Ant Design组件库](https://ant.design/)
- [Tailwind UI](https://tailwindui.com/)

---

**开始开发**：
1. 确认技术栈和功能范围
2. 创建GitHub仓库
3. 按Sprint计划执行
4. 每日进度同步

**预计完成时间**：2周后上线MVP版本
