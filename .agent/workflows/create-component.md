---
description: Create a new component in the project, including CMS updates and Graph query generation.
---

This workflow guides you through creating a new component, pushing its definition to the CMS, and generating the necessary GraphQL queries and types.

1.  **Create Component Directory**
    Create a new directory for your component in `src/cms/components/`.
    ```bash
    mkdir src/cms/components/[ComponentName]
    ```

2.  **Define Content Type**
    Create a `[ComponentName].opti-type.json` file in the component directory.
    Example structure:
    ```json
    {
        "key": "[ComponentName]",
        "displayName": "[Component Name]",
        "description": "Description of the component",
        "baseType": "component",
        "properties": {
            "Title": {
                "type": "string",
                "displayName": "Title",
                "required": true
            },
            "Image": {
                "type": "contentReference",
                "displayName": "Image",
                "allowedTypes": ["Image"]
            }
        }
    }
    ```

3.  **Define Styles (Optional)**
    Create a `[ComponentName].opti-style.json` file if needed.
    Example structure:
    ```json
    {
        "key": "[ComponentName]Default",
        "displayName": "Default",
        "contentType": "[ComponentName]",
        "nodeType": "component"
    }
    ```

4.  **Push Content Type to CMS**
    // turbo
    Run the type push script to update the CMS with the new content type.
    ```bash
    npm run type:push [ComponentName]
    ```

5.  **Push Styles to CMS**
    // turbo
    Run the style push script to update the CMS with the new styles.
    ```bash
    npm run style:push [ComponentName]
    ```

6.  **Update Local Schema**
    // turbo
    Run codegen to pull the updated schema from the CMS. This ensures your local types match the remote CMS.
    ```bash
    npm run codegen
    ```

7.  **Create GraphQL Query**
    Create a `[ComponentName].graphql` file in the component directory.
    **Important:**
    - The fragment name MUST match the component name (e.g., `fragment [ComponentName] on [ComponentName]`).
    - For `contentReference` fields (like images), use the `...ContentUrl` fragment.
    - For `string` fields with `format: "html"`, you must select the subfield `{ html }` or `{ json }`.
    
    Example:
    ```graphql
    fragment [ComponentName] on [ComponentName] {
        Title
        Image {
            ...ContentUrl
        }
    }
    ```

8.  **Register Component in GraphQL**
    Add your new component fragment to `src/cms/components/allComponents.graphql`.
    Add `...[ComponentName]` to the `AllComponentsExceptGrid` fragment list.
    ```graphql
    fragment AllComponentsExceptGrid on _IComponent {
        ...Text
        ...Image
        # ... other components
        ...[ComponentName]
    }
    ```

9.  **Generate Query SDK**
    // turbo
    Run codegen again to generate the TypeScript SDK for your new query.
    ```bash
    npm run codegen
    ```

10. **Implement Component**
    Create the `[ComponentName].astro` file and use the generated types.
    **Important:** Use a relative path to import the SDK (e.g., `../../../../__generated/sdk`).
    
    ```astro
    ---
    import { type [ComponentName]Fragment } from '../../../../__generated/sdk';
    import { Image as AstroImage } from 'astro:assets';
    
    interface Props {
        data: [ComponentName]Fragment;
    }
    
    const { data } = Astro.props;
    const imageUrl = (data.Image as any)?.item?.Url || (data.Image as any)?.url?.default;
    ---
    <div class="p-4">
        <h1>{data.Title}</h1>
        {imageUrl && <AstroImage src={imageUrl} inferSize alt="" />}
    </div>
    ```

11. **Register Component in Astro**
    Update `src/cms/components/_Components.astro` to enable rendering of your new component.
    1. Import the component at the top:
       ```typescript
       import [ComponentName] from './[ComponentName]/[ComponentName].astro';
       ```
    2. Add the rendering logic in the main block:
       ```astro
       {
           componentType === '[ComponentName]' && (
               <[ComponentName]
                   key={data?.key}
                   contentPayload={contentPayload}
                   data={component}
                   displaySettings={displaySettings}
               />
           )
       }
       ```

12. **Verify Component**
    // turbo
    Run the type check to ensure everything is wired up correctly.
    ```bash
    npm run check
    ```
