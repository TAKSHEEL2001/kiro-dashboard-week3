# Design Document: India GDP Dashboard

## Overview

The India GDP Dashboard is a React-based single-page application that visualizes India's economic and social indicators. The application loads historical data from a CSV file containing GDP growth rates and divorce rates spanning from 1961 to 2021. The dashboard presents two synchronized line charts with interactive tooltips, summary statistics, and a responsive layout that adapts to different screen sizes. The application is built with React, styled with modern UI components, and designed for deployment on AWS Amplify.

## Architecture

The application follows a component-based architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    React Application                     │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Dashboard Container Component           │   │
│  │  (Main layout, state management, data loading)   │   │
│  └──────────────────────────────────────────────────┘   │
│                          │                               │
│         ┌────────────────┼────────────────┐              │
│         │                │                │              │
│    ┌────▼────┐    ┌─────▼──────┐   ┌────▼────┐         │
│    │ Header  │    │  Charts    │   │ Summary │         │
│    │Component│    │ Container  │   │ Stats   │         │
│    └─────────┘    └────────────┘   └─────────┘         │
│                          │                               │
│         ┌────────────────┼────────────────┐              │
│         │                │                │              │
│    ┌────▼──────┐   ┌────▼──────┐   ┌────▼──────┐       │
│    │ GDP Chart │   │ Divorce   │   │ Responsive│       │
│    │ Component │   │ Chart     │   │ Grid      │       │
│    └───────────┘   │ Component │   └───────────┘       │
│                    └───────────┘                        │
│                                                           │
│  ┌──────────────────────────────────────────────────┐   │
│  │         Data Processing Layer                     │   │
│  │  (CSV parsing, data validation, transformation)  │   │
│  └──────────────────────────────────────────────────┘   │
│                          │                               │
│  ┌──────────────────────────────────────────────────┐   │
│  │         Data Source (CSV File)                    │   │
│  └──────────────────────────────────────────────────┘   │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

## Components and Interfaces

### 1. Dashboard Container Component
- **Responsibility**: Main application component that manages state and orchestrates data flow
- **Props**: None (root component)
- **State**: 
  - `data`: Parsed CSV data array
  - `loading`: Boolean indicating data load status
  - `error`: Error message if data loading fails
- **Methods**:
  - `loadCSVData()`: Loads and parses CSV file on component mount
  - `calculateStatistics()`: Computes min, max, average for both metrics

### 2. Header Component
- **Responsibility**: Displays dashboard title and metadata
- **Props**: 
  - `title`: string
  - `subtitle`: string
- **Renders**: Title, subtitle, and dashboard metadata

### 3. Chart Component (Reusable)
- **Responsibility**: Renders a line chart with interactive tooltips
- **Props**:
  - `data`: Array of data points
  - `title`: Chart title
  - `xAxisLabel`: X-axis label
  - `yAxisLabel`: Y-axis label
  - `dataKey`: Key to access data values
  - `color`: Chart line color
- **Features**: Tooltips on hover, responsive sizing

### 4. Summary Statistics Component
- **Responsibility**: Displays key metrics for both indicators
- **Props**:
  - `gdpStats`: Object with min, max, average GDP growth rate
  - `divorceStats`: Object with min, max, average divorce rate
- **Renders**: Statistics cards with formatted values

### 5. Responsive Grid Layout
- **Responsibility**: Manages responsive layout for charts and statistics
- **Breakpoints**:
  - Mobile (< 768px): Single column layout
  - Tablet (768px - 1024px): Two column layout
  - Desktop (> 1024px): Two column layout with optimized spacing

## Data Models

### CSV Data Structure
```typescript
interface GDPDataPoint {
  Year: number;
  GDP_In_Billion_USD: number;
  Per_Capita_in_USD: number;
  Percentage_Growth: number;        // GDP Growth Rate
  Divorce_Rate_Percent: number;     // Divorce Rate
  Divorce_Count: number;
}
```

### Processed Data Structure
```typescript
interface ProcessedDataPoint {
  year: number;
  gdpGrowthRate: number;
  divorceRate: number;
  gdpBillion: number;
}
```

### Statistics Structure
```typescript
interface Statistics {
  min: number;
  max: number;
  average: number;
  count: number;
}
```

### Chart Configuration
```typescript
interface ChartConfig {
  title: string;
  xAxisLabel: string;
  yAxisLabel: string;
  dataKey: string;
  color: string;
  unit: string;
}
```



## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: CSV Data Completeness
*For any* valid CSV file with GDP and divorce rate data, when the dashboard loads, all data points from the CSV should be rendered in their respective charts without omission.
**Validates: Requirements 1.1, 2.1**

### Property 2: GDP Chart Axis Configuration
*For any* GDP growth rate dataset, the chart's x-axis should display years in chronological order and the y-axis should display growth rate percentages with appropriate scaling.
**Validates: Requirements 1.2**

### Property 3: Divorce Chart Axis Configuration
*For any* divorce rate dataset, the chart's x-axis should display years in chronological order and the y-axis should display divorce rates with appropriate scaling.
**Validates: Requirements 2.2**

### Property 4: CSV Data Source Independence
*For any* dashboard instance, all displayed data should originate from the local CSV file, with no external API calls made during data loading or visualization.
**Validates: Requirements 1.3, 2.3, 4.3**

### Property 5: Tooltip Data Accuracy for GDP
*For any* data point on the GDP chart, hovering over it should display a tooltip containing the exact year and growth rate value matching the underlying data.
**Validates: Requirements 1.4**

### Property 6: Tooltip Data Accuracy for Divorce
*For any* data point on the divorce chart, hovering over it should display a tooltip containing the exact year and divorce rate value matching the underlying data.
**Validates: Requirements 2.4**

### Property 7: Dual Chart Rendering
*For any* valid dataset, the dashboard should render both GDP and divorce rate charts simultaneously on the same page without either chart being hidden or omitted.
**Validates: Requirements 3.1**

### Property 8: Responsive Layout Adaptation
*For any* viewport size (mobile, tablet, desktop), the dashboard's grid layout should adapt appropriately, with charts remaining visible and properly arranged according to the breakpoint.
**Validates: Requirements 3.2, 3.3**

### Property 9: Statistics Calculation Correctness
*For any* dataset, the displayed summary statistics (minimum, maximum, average) for both GDP growth rate and divorce rate should match the mathematically correct values computed from the data.
**Validates: Requirements 3.4**

### Property 10: Header Presence
*For any* dashboard render, the header component should be present and display the dashboard title and relevant metadata.
**Validates: Requirements 5.4**

### Property 11: CSV Column Extraction
*For any* valid CSV file, the parser should successfully extract the Percentage_Growth (GDP growth rate) and Divorce_Rate_Percent columns and make them available for visualization.
**Validates: Requirements 6.1**

### Property 12: CSV Data Validation
*For any* CSV file, the parser should validate that required columns exist and contain numeric data, rejecting files with missing columns or non-numeric values in critical fields.
**Validates: Requirements 6.2**

### Property 13: Error Handling Gracefully
*For any* invalid or malformed CSV data, the system should catch parsing errors and display user-friendly error messages without crashing the application.
**Validates: Requirements 6.3**

### Property 14: CSV Round-Trip Consistency
*For any* valid dataset parsed from CSV, serializing the parsed data back to CSV format and re-parsing it should produce an equivalent data structure with the same values.
**Validates: Requirements 6.4**

## Error Handling

The dashboard implements comprehensive error handling at multiple levels:

### Data Loading Errors
- **CSV File Not Found**: Display message "Unable to load data file. Please ensure India_GDP_Data.csv is in the project directory."
- **CSV Parse Error**: Display message "Error parsing CSV file. Please check the file format."
- **Invalid Data**: Display message "Some data points contain invalid values and will be skipped."

### Validation Errors
- **Missing Columns**: Validate that Percentage_Growth and Divorce_Rate_Percent columns exist
- **Non-numeric Values**: Validate that data values are numeric and within expected ranges
- **Empty Dataset**: Handle case where CSV is empty or contains no valid data points

### UI Error States
- Loading state with spinner while data is being fetched
- Error state with user-friendly message and retry option
- Empty state if no valid data is available

## Testing Strategy

### Unit Testing Approach
Unit tests verify specific examples and edge cases:
- CSV parsing with valid data
- CSV parsing with missing columns
- CSV parsing with non-numeric values
- Statistics calculation with sample datasets
- Component rendering with various data sizes
- Responsive layout at different viewport sizes
- Tooltip content accuracy

### Property-Based Testing Approach
Property-based tests verify universal properties across many randomly generated inputs:
- Use **fast-check** library for JavaScript/React property-based testing
- Configure each property test to run minimum 100 iterations
- Generate random CSV datasets with varying sizes and value ranges
- Verify properties hold across all generated inputs
- Each property test tagged with requirement references

### Test Implementation Requirements
- Each correctness property must have exactly one corresponding property-based test
- Property tests must be tagged with format: `**Feature: india-gdp-dashboard, Property {number}: {property_text}**`
- Property tests must reference the requirements they validate
- Tests should avoid mocking to ensure real functionality is verified
- Both unit and property tests should be co-located with source files using `.test.ts` or `.test.tsx` suffix

### Testing Libraries
- **Unit Testing**: Jest (standard React testing framework)
- **Property-Based Testing**: fast-check (JavaScript property-based testing library)
- **Component Testing**: React Testing Library (for component interaction testing)

