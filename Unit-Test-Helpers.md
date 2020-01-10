## BAW Services

  ```javascript
  TestBed.configureTestingModule({
    providers: [...testBawServices]
  });
  ```

## App Config Service

  ```javascript
  TestBed.configureTestingModule({
    providers: [...testAppInitializer]
  });
  ```

## HTTP Interceptor

  ```javascript
  TestBed.configureTestingModule({
    providers: [...testAppInitializer]
  });
  ```

## HTTP Requests

  ```javascript
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule]
    });

    httpMock = TestBed.get(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });
  ```

## Session Storage

  ```javascript
  beforeEach(() => {
    Object.defineProperty(window, "sessionStorage", {
      value: mockSessionStorage
    });
  }

  afterEach(() => {
    sessionStorage.clear();
  })
  ```

## Formly

  ```javascript
  TestBed.configureTestingModule({
    imports: [
      FormlyModule.forRoot(formlyRoot)
    ]
  });

  beforeEach(() => {
    // Clear form component schema. Eg:
    component.schema.model = { edit: {} };
  });
  ```

## General
- Have you added `SharedModule`?

    ```javascript
    TestBed.configureTestingModule({
      imports: [SharedModule]
    });
    ```

- If the component has any form of routing (including `ActivatedRoute`):

    ```javascript
    TestBed.configureTestingModule({
      imports: [RouterTestingModule]
    });
    ```

- Need to change the size of the browser?

  - Prepend the unit test file with the following:

    ```javascript
    /// <reference types="karma-viewport" />
    ```

  - Set the size of the window using the following options (sizes relate to bootstrap):

    ```javascript
    viewport.set("extra-large");
    viewport.set("large");
    viewport.set("medium");
    viewport.set("small");
    viewport.set("extra-small");
    ```