# Solution release workflow

The GitHub Actions workflow separates authoring, INT aggregation, and promotion:

```mermaid
flowchart TD
    dev[Dev environment] --> unmanaged[Export unmanaged solution source]
    unmanaged --> branch[Commit to development branch]
    branch --> pr[Manual PR]
    pr -->|Approved and merged| dispatch[Release manager runs Build Release Solution]

    dispatch --> export[Export selected individual solution from Dev as managed]
    export --> import[Import individual solution into INT]
    import --> add[Add root components and required dependencies]
    add --> release[Update existing unmanaged Release solution in INT]
    release --> package[Export cumulative Release solution as managed]
    package --> artifact[Store artifact with build run ID]
    artifact --> more{More individual solutions to add?}
    more -->|Yes: run Build Release Solution again| dispatch
    more -->|No: use the final build run ID| promote[Run Promote Release Solution]
    promote --> qa[QA]
    qa --> pprod[PProd]
    pprod --> prod[Prod]
```

1. Developers work in unmanaged individual solutions in the `dev` environment. The existing **Export and Unpack Solution** workflow commits the unmanaged source to a development branch for the manual PR.
2. After approval, a release manager runs **Build Release Solution**. It exports the named individual solution as managed from `dev`, imports it into `int`, adds its root components and required dependencies to an unmanaged Release solution in INT, and exports that Release solution as managed.
3. The managed package is saved as a GitHub Actions artifact for 90 days. Record the build run ID shown in the summary.
4. Run **Promote Release Solution**, provide that build run ID, and choose `qa`, `pprod`, or `prod`. Each promotion downloads and imports the exact managed package produced by the build run.

Run the build once for each individual solution in a release. The unmanaged Release solution in INT accumulates those components; promote the artifact from the final build after all intended solutions have been added. Supply a higher `release_version` on each build.

## GitHub environment configuration

Create GitHub Environments named `dev`, `int`, `qa`, `pprod`, and `prod`. For each environment, configure:

- `DATAVERSE_URL` as an environment variable.
- `TENANT_ID`, `CLIENT_ID`, and `CLIENT_SECRET` as secrets.

The service principal must have the Dataverse permissions needed to export/import solutions and add components. The Release solution in INT must be unmanaged. The workflow creates it if absent, using the `PACCLI` publisher; if it already exists, it must also be unmanaged.

Use a new, increasing four-part `release_version` each time a managed Release package is built. Promote a build using its run ID before its artifact expires.
