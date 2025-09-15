# grid布局

## 1. 基本概念

### 1.1 容器和项目

采用网格布局的区域，称为容器（container）。容器内部采用网格定位的子元素，称为项目（item）。

### 1.2 行和列

容器里面的水平区域称为行（row），垂直区域称为列（column）。

### 1.3 单元格

行和列的交叉区域，称为单元格（cell）。

### 1.4 网格线

划分网格的线，称为网格线（grid line）。水平网格线划分出行，垂直网格线划分出列。

## 2. 基本属性

### 2.1 display

指定一个容器采用网格布局。

```css
display: grid | inline-grid;
```

### 2.2 grid-template-columns

定义每一列的列宽。

```css
grid-template-columns: 100px 100px 100px;
```

### 2.3 grid-template-rows

定义每一行的行高。

```css
grid-template-rows: 100px 100px 100px;
```

### 2.4 grid-template-areas

定义区域。

```css
    
