## BAW Services

  ```typescript
  createComponentFactory({
    component: MockComponent,
    imports: [MockBawApiModule],
  });
  ```

## App Config Service

  ```typescript
  createComponentFactory({
    component: MockComponent,
    imports: [MockAppConfigModule],
  });
  ```

## Formly

  ```typescript
  createComponentFactory({
    component: MockComponent,
    imports: [...testFormImports],
    declarations: [FormComponent],
    mocks: [ToastrService],
  });
  ```

## General
- Have you added `SharedModule`?

    ```typescript
    createComponentFactory({
      component: MockComponent,
      imports: [SharedModule],
    });
    ```

- If the component uses any directives, but cannot import the `SharedModule`

    ```typescript
    createComponentFactory({
      component: MockComponent,
      imports: [DirectivesModule],
    });
    ```

- Need to change the size of the browser?

  - Set the size of the window using the following options (sizes relate to bootstrap):

    ```typescript
    viewport.set("extra-large");
    viewport.set("large");
    viewport.set("medium");
    viewport.set("small");
    viewport.set("extra-small");
    ```