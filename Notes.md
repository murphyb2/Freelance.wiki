# Thoughts, To-Dos, notes, ideas:

- What types of analysis should be included in jobs summary?
    - YTD earnings
    - Monthly earnings
    - Server side or client side calculations?
        - If client side, what react library? D3?
        - If server side, what library? Already build in?
- SOW Generator?

## Server Side
- DataAccess and the repository pattern
    - Can the existing class in that project be called a repository
    - Move IReadOnlyCollection implementation to DataAccess?
        - Do we need readonly functionality in the controller?
- Dependency injection for each controller
    - What framework?
- Development database instance, sandbox db for different users
    - Can we use existing AWS instance?

## Client Side
- Separate API calls between get all jobs and get by ID

