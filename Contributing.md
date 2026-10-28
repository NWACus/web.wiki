Thank you for your interest in contributing to the AvyWeb! This guide will help you make meaningful contributions.

Please fill out our [tech volunteer form](https://nwac.us/technology-volunteer-outreach/) so we know who you are and what you're interested in!

## Getting Started

1. **Set up your development environment** - Follow the [Getting Started](Getting-Started) guide
2. **Understand our development guide** - Read the [Coding Guide](https://github.com/NWACus/web/blob/main/docs/coding-guide.md) page
3. **Review this guide** - Continue below for contribution guidelines

## Finding Work
You can start by looking at our list of issues. We do our best to keep the tags on those updated best we can. If the issue is not assigned to someone, it means no one is currently working on it.

- Check the GitHub Issues board for open issues
- Look for issues labeled [`good-first-issue`](https://github.com/NWACus/web/labels/good%20first%20issue) if you're new
- Discuss large features with the team before starting work

## Code Changes

If you found an issue you'd like to work on but need more context, it is best to ask questions directly in the issue. The repo issues are monitored by volunteers and NWAC staff who would be able to help provide more details when needed. Please be patient. We are a tiny team.

You can email us at [developer@nwac.us](mailto:developer@nwac.us) to request to be added to our Slack channel where you can sign up to help with larger issues with a more specific timeline and talk with other volunteers who are helping out with AvyWeb.


### Making Changes

1. Create a feature branch from main:
   ```shell
   git checkout -b feature/your-feature-name
   ```

2. Make your changes following the existing code style

3. Test your changes:
    
    **Frontend changes:** Test in your browser at `localhost:3000`
    - Test responsive design at common breakpoints
    - Ensure accessibility (keyboard navigation, screen readers)
    - Test across browsers (Chrome, Safari, Firefox)
    - Add necessary TypeScript types
   
    **Email changes:** Test using `pnpm email:dev` at `localhost:3001`
    - Test email rendering using the preview server (`pnpm email:dev`)
    - Test across email clients (if possible)
    - Ensure responsive design for mobile
    - Always use the `sendEmail` utility function

    **Database changes:** Test against a fresh seeded database
    - Update the Payload schema definition
    - Generate a migration: `pnpm payload migrate:create <descriptive_name>`
    - Check it with `pnpm migrate:check` (see [migration safety](https://github.com/NWACus/web/blob/main/docs/migration-safety.md))
    - Test against a fresh database
    - Document schema changes in PR description and note any data migrations needed
    - Update seed data if necessary

4. Commit your changes with clear and intentional messages
  > [!IMPORTANT]
  > All commits must be GPG signed. See [Git Workflow](Git-Workflow) for setup.

5. Push your branch:
   ```shell
   git push origin feature/your-feature-name
   ```

## Pull Request Process

### Submitting Your PR

1. Open a pull request filling out the entire template
2. Reference any related issues (e.g., "Fixes #123")
3. Ensure all checks pass (linting, tests, etc.). Before pushing, run:
   - `pnpm tsc` and `pnpm lint`
   - `pnpm test`
   - `pnpm fallow:audit` (dead code / duplication, see [fallow docs](https://github.com/NWACus/web/blob/main/docs/fallow.md))
   - `pnpm test:e2e:afp-products` if you touched a native AFP product page (see [e2e mocks](https://github.com/NWACus/web/blob/main/docs/afp-products/e2e-mocks.md))
4. Request review from `PR Reviewers`
5. Add the `visual-recap` label if an interactive recap would help review (large or UI-heavy diffs, schema, access control or architecture changes). See [triage labels](https://github.com/NWACus/web/blob/main/docs/agents/triage-labels.md).


### PR Guidelines

- **Scope** - Keep PRs focused on a single feature or fix
- **Size** - Aim for reviewable PRs
- **Testing** - Describe how you tested your changes
- **Documentation** - Fill out the entire PR template
- **Database changes** - Note any schema migrations or seed data updates

### Code Review

- Be open to feedback and suggestions
- Ask clarifying questions if feedback is unclear
- Respond to review comments within 48 hours when possible or your PR might be closed
- Make requested changes and re-request review


## Using Claude for Code Help

Approved team members (part of the `claude-users` GitHub team) can request code changes via GitHub issues mentioning `@claude`.

For instructions and best practices, see [Claude GitHub Issues Guide](/NWACus/web/blob/main/docs/claude-github-issues.md).

## Recognition

Contributors to meaningful features and fixes will be recognized in:
- Release notes
- Project README

## Code of Conduct

We're committed to providing a welcoming and inclusive environment. Please:
- Be respectful and professional
- Welcome feedback from others
- Focus on the work, not the person
- Report any issues to project maintainers

## Submitting Bug Reports

When reporting bugs, include:
- Clear description of the issue
- Steps to reproduce
- Expected vs. actual behavior
- Your environment (OS, browser, etc.)
- Screenshots if applicable
- Error messages or logs


## Questions? or Need Help?

Don't hesitate to ask! The team is here to help. You can:

- **Questions?** Comment on the issue or PR or if needed create a GitHub discussion
- **Stuck?** Reach out to a team member in Slack or comment on the issue
- **Bug?** Open an issue with reproduction steps
- **Documentation unclear?** Let us know so we can improve it or feel free to make a PR to update it yourself

Thank you for contributing!