# Problem Statement
As a developer, I need a Tabs component that allows me to organize and display content in a structured manner using tabbed navigation. It supports various functionalities such as dynamic tab creation, easy tab switching, and customizable tab headers to handle diverse content display needs. The Tabs component provides a flexible and user-friendly interface, making it easy for users to navigate and interact with different sections of content within the application.

### Design

![image](https://github.com/user-attachments/assets/cf7c14a7-2778-4064-a00b-2ed897a62c8a)

 
**The following are the properties to be exposed:**

## TabConfig
*   callBack?: () => void;
*   component: React.ReactNode;
*   disabled?: boolean;
*   icon?: IconType;
*   iconPosition?: 'top' | 'bottom' | 'end' | 'start';
*   label: string;
*   tabHeight?: string | number;
*   tabWidth?: string | number;
*   value: number;

## TabPanelProps
*   initialTabIndex: number;
*   orientation?: 'horizontal' | 'vertical';
*   scrollOnTabLength: number;
*   tabs: TabConfig[];

```
<Tabs
    Change={handleChange}
    value={value}
    variant={variant}
    scrollButtons="auto"
    orientation={orientation}
/>

```