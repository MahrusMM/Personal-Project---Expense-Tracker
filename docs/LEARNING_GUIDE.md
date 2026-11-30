# M Budget — Code Walkthrough and Interview Preparation

Use this guide with the actual repository open. The objective is understanding, not memorizing.

## 1. Big picture: what happens when you add an expense?

Trace the flow in this exact order:

1. `frontend/src/pages/Expenses.tsx` — find `handleSubmit`, `parseFloat(amount)`, and `API.post('/expenses/', ...)`.
2. `frontend/src/lib/api.ts` — see the Axios `baseURL` and request interceptor that attaches `Authorization: Bearer <token>`.
3. `backend/main.py` — find where `expenses.router` is registered.
4. `backend/routers/expenses.py` — locate `@router.post('/')`, `Depends(get_db)`, and `Depends(security.get_current_user)`.
5. `backend/schemas.py` — locate `ExpenseCreate` and `ExpenseResponse`. Ask what data is accepted and what the API returns.
6. `backend/models.py` — locate `Expense`, its `user_id`, and its `category_id` foreign key.
7. `backend/database.py` — locate `SessionLocal`, `get_db`, and how the session is closed.

### Plain-language vocabulary

- **Frontend:** the interface the user interacts with.
- **Backend/API:** code that receives requests, checks them, performs operations, and sends responses.
- **HTTP POST:** asks the server to create something.
- **JSON:** a data format for sending structured values.
- **Pydantic schema:** validates/parses incoming values and defines expected outgoing data.
- **ORM/SQLAlchemy model:** maps Python classes to relational database tables.
- **Session/transaction:** a unit of work with the database; `commit()` saves a change.
- **Authentication:** identifies a user; **authorization:** checks what that user can access.

## 2. Explain the code in your own words

Start with `backend/routers/expenses.py`:

```python
@router.post("/", response_model=schemas.ExpenseResponse)
def create_expenses(
    expense: schemas.ExpenseCreate,
    db: Session = Depends(get_db),
    current_user = Depends(security.get_current_user),
):
    new_expense = models.Expense(
        amount=expense.amount,
        subcategory_id=expense.subcategory_id,
        date=expense.date,
        notes=expense.notes,
        category_id=expense.category_id,
        user_id=current_user.id,
    )
    db.add(new_expense)
    db.commit()
    db.refresh(new_expense)
    return new_expense
```

Notice:

- `@router.post("/")` exposes a POST route under the router prefix `/expenses`.
- FastAPI resolves `db` and `current_user` using dependency injection.
- The server takes `user_id` from the authenticated user, not from the client-supplied form.
- `db.add` stages the new model; `db.commit` persists it; `db.refresh` reloads database-populated fields.
- `response_model` controls the serialized response shape.

### First practice questions

1. Why shouldn't a client be allowed to choose an arbitrary `user_id` when creating an expense?
2. What would change if the code skipped `db.commit()`?
3. What is the difference between `ExpenseCreate` and the `Expense` SQLAlchemy model?
4. Which line causes the frontend to send the request, and which function actually saves it?
5. Where is the JWT attached? Where is it validated?

## 3. Bugs to understand and fix, one at a time

**Bug A — Update route field mismatch:** `update_expenses` reads `expense.description`, but `ExpenseCreate` doesn't include that attribute. Compare the schema and model. What field was likely intended?

**Bug B — Optional subcategory mismatch:** The frontend uses `null` when no subcategory is selected, while `ExpenseCreate` declares a required `int`. Decide whether the business rule should require a subcategory; then make frontend, schema, and database model consistent.

**Bug C — Ownership and data integrity:** The create route checks who the user is, but it does not appear to check whether the supplied category/subcategory belongs to that same user. Design a cross-user test before editing the route.

**Bug D — Money representation:** Monetary fields use `Float`. Explain why binary floating-point can be imprecise and consider `Numeric`/decimal or integer minor units.

## 4. Interview explanation template

> M Budget is a full-stack finance tracker I built using React and TypeScript for the client, FastAPI for the REST API, and PostgreSQL with SQLAlchemy for persistence. The user interface sends requests to endpoints responsible for income, expenses, budgets, categories and reports. I built authentication using hashed passwords and JWTs, with endpoints tied to the authenticated user. I have been reviewing the project to improve security, data validation, tests, and deployment readiness.

Only claim details you have actually verified and can explain. If asked about tradeoffs, name a limitation you identified and what you're doing to improve it.

## 5. Suggested learning sequence

1. UI states and form submission (`useState`, `useEffect`, `async/await`).
2. HTTP/REST and Axios.
3. FastAPI routes and dependency injection.
4. Pydantic validation.
5. SQL tables, foreign keys, queries and SQLAlchemy sessions.
6. Password hashing, JWTs, authentication and authorization.
7. Reports, aggregations, charts, date ranges and edge cases.
8. Debugging, automated tests, configuration and deployment.

**Checkpoint:** When you can trace one expense from the browser to PostgreSQL and back, rebuild the endpoint from a blank file with guidance rather than copying it.
