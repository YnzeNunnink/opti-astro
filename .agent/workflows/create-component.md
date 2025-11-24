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
    Example:
    ```graphql
    fragment [ComponentName]Data on [ComponentName] {
        Title
    }
    ```

8.  **Generate Query SDK**
    // turbo
    Run codegen again to generate the TypeScript SDK for your new query.
    ```bash
    npm run codegen
    ```

9.  **Implement Component**
    Create the `[ComponentName].astro` file and use the generated types.
    You can also create `[ComponentName]Styling.ts` for Tailwind classes.
    ```astro
    ---
    import { type [ComponentName]DataFragment } from '@/__generated/sdk';
    
    interface Props {
        data: [ComponentName]DataFragment;
    }
    
    const { data } = Astro.props;
    ---
    <div class="p-4">
        <h1>{data.Title}</h1>
    </div>
    ```
