# Movie Database Project — Fix Plan

## Phase 1: Critical Fixes

### 1.1 Fix `controllers/people.js` malformed exports
- Remove the route path strings from every `module.exports` assignment
- Change `module.exports.allPeople = ('/people', catchAsync(async...))` → `module.exports.allPeople = catchAsync(async...)`
- Repeat for all 7 exports in the file

### 1.2 Add environment variable support
- Install `dotenv` package
- Create a `.env` file (and `.env.example` for the repo) with:
  - `SESSION_SECRET`
  - `MONGODB_URI`
- Update `app.js` to use `process.env` for the session secret (line 39) and MongoDB URI (line 7)
- Add `.env` to `.gitignore`

### 1.3 Re-enable Joi validation
- Uncomment and complete the movie and person schemas in `schemas.js`
- Uncomment the `isValidMovie` middleware call in `routes/movies.js`
- Add equivalent validation middleware to people routes

## Phase 2: Security & Cleanup

### 2.1 Remove debug artifacts
- Remove `console.log(result)` in `middleware.js` (line 19)
- Remove `console.log(people)` in `controllers/movies.js` (line 72)
- Remove any other stray `console.log` statements in controllers
- Move `locus` from `dependencies` to `devDependencies` in `package.json` (or remove it entirely)

### 2.2 Fix Notification model
- Update `models/notification.js` to use `mongoose.Schema.Types.ObjectId` with `ref` for `movieID`, `reviewID`, and `personID` instead of plain strings
- Add a `createdAt` timestamp field (or use `{ timestamps: true }` in schema options)
- Update any controller code that creates notifications to pass ObjectIds

## Phase 3: Testing

### 3.1 Set up a test framework
- Install Jest (or Mocha + Chai) as a devDependency
- Update the `test` script in `package.json`
- Add a basic test structure: `tests/` directory with files mirroring controllers

### 3.2 Write initial tests
- Route-level tests for movies (GET /movies, GET /movies/:id)
- Route-level tests for users (signup, login, logout)
- Route-level tests for reviews (create, delete)
- Middleware tests (auth checks, validation)

## Phase 4: Minor Improvements

### 4.1 Complete incomplete features
- Finish or remove the commented-out person follow functionality in controllers
- Ensure the user unfollow function in `controllers/users.js` (line 121) is wrapped in `catchAsync`

### 4.2 Frontend validation
- Expand `public/js/validateForms.js` to cover all form inputs
- Ensure Bootstrap validation classes are applied consistently

### 4.3 Dev tooling
- Add `nodemon` as a devDependency for auto-restart during development
- Add a `"start:dev"` script in `package.json`
