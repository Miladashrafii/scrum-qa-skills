# Playwright patterns

Use these with the rules in SKILL.md. Prefer the repository's existing fixtures and page objects when they already do the same job.

## Auth fixture

Create storage state out of band, through the team's approved login, and point `STORAGE_STATE` at that file. Do not commit the file. Do not put a password in the spec.

```ts
import { test as base, expect, type Page } from "@playwright/test";

type Fixtures = { authedPage: Page };

export const test = base.extend<Fixtures>({
  authedPage: async ({ browser }, use) => {
    const storageState = process.env.STORAGE_STATE;
    if (!storageState) throw new Error("STORAGE_STATE is not set");
    const context = await browser.newContext({ storageState });
    const page = await context.newPage();
    await use(page);
    await context.close();
  },
});

export { expect };
```

Keep the session-loss spec in its own Playwright project. Give that project a fresh context, leave it out of the authenticated dependency chain, and run it after the other projects.

## Waiting

Assert the outcome the case names.

```ts
await expect(page.getByRole("status")).toHaveText("Saved");
await expect(page).toHaveURL(/\/orders\/\d+/);
```

For a condition that becomes true after a short, real delay, poll the assertion. Do not insert `waitForTimeout`.

```ts
await expect.poll(async () => page.getByRole("row").count()).toBeGreaterThan(0);
```

`networkidle` is a last resort on a page that never goes quiet. Prefer a response or an element the case names.

## Real service and stubs

Call the handed-off `baseURL`. Mock a third party when the case needs that party to answer in a way you cannot safely arrange. Leave the service under test on the real gateway.

```ts
await page.route("**/maps.example/**", (route) =>
  route.fulfill({ status: 200, contentType: "application/json", body: "{}" }),
);
```

When the real service cannot produce the case, mark the test and the run row `stub` and say why. Do not assert a mocked body as proof that the service works.

API cases use Playwright's `request` fixture against the same base URL. Compare status and body with the contract.

## Page object

Add one when a second spec uses the same screen. Keep the object's methods aligned with the case steps. A screen with a single spec keeps its actions in the spec.

```ts
export class OrdersPage {
  constructor(private readonly page: Page) {}

  async open() {
    await this.page.goto("/orders");
  }

  row(name: string) {
    return this.page.getByRole("row", { name });
  }
}
```

## Trace and flake triage

CI already retries once and keeps the trace, the screenshot, and the HTML report. Read them in this order: the assertion message, the screenshot, the action that failed in the trace, then the network row for the call the case cares about.

Change the test only when the trace shows the test was waiting on the wrong signal. A selector that needs a sleep is a selector to replace, or a missing test id to request. Quarantine with `test.fixme` only when the user accepts the case as blocked, and record Blocked in the run with the same reason.

## Sharding

Shard when a full local run of this suite is regularly slower than about ten minutes. A handful of specs stays in one job. Use Playwright's shard index in the existing GitLab job, publish a blob report per shard, and merge the reports before you treat the pipeline as one result. A shard you have not seen finish is not a green suite.

## Data

Build the rows the test needs inside the test, with a unique suffix, and clean up the rows that test created. A case that needs a role or a fixture the environment does not have is Blocked. Do not change a shared admin just to manufacture the negative case.
