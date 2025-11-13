# Sin Filtro Coffee Shop

Hey team! I'm heading out on vacation but we need to get the coffee menu feature done before the sprint ends. I've set up the basic app structure - the home page is done, styling is in place, and the layout is ready to go.

**What's already done:**
- Rails app initialized with PostgreSQL
- Layout with header/nav/footer
- CSS styling (don't touch it, it's good)
- Home page with logo and shop info
- Root route works

**What needs to be done:** Build out the Coffee resource so customers can browse our menu

## Sprint Todo: Coffee Menu Feature

### 1. Model & Database

- [ ] Generate Coffee model with attributes: name, price, description
- [ ] Run migration and verify schema

### 2. Validations

- [ ] Add appropriate validations to the Coffee model

### 3. Seed Data

- [ ] Create seeds with the following drinks:
    - **Café de Olla** - $4.50 - "Traditional Mexican coffee brewed with cinnamon and piloncillo"
    - **Mexican Hot Chocolate** - $5.00 - "Rich chocolate drink made with Mexican chocolate, cinnamon, and a hint of chili"
    - **Horchata Cold Brew** - $5.50 - "Smooth cold brew infused with cinnamon and vanilla, inspired by traditional horchata"

### 4. Routes

- [ ] Add RESTful routes for coffees index and show

### 5. Controller

- [ ] Create CoffeesController with index and show actions

### 6. Views

- [ ] Build index view with coffee table (use `<section>`, `<h2>`, `<table>` with `<thead>` and `<tbody>`)
- [ ] Build show view with full coffee details (use `<section>`, `<h2>`, `<p>` tags)

### 7. Integration Testing

- [ ] Verify navbar Menu link works (currently broken until routes exist)
- [ ] Test full navigation flow: home → menu → coffee details → back to menu

## Notes

- All styling is done - sections, tables, links, everything. Just use semantic HTML and it'll look good.
- The navbar has a todo comment for the Menu link - you'll need to add it once the routes exist.
- Stick to the REST pattern: index for list, show for details. We're only doing read operations for now.
- If you need to reset the database: `rails db:migrate:reset db:seed`

## Acceptance Criteria

- Coffee model exists with all fields and validations
- Database has seed data
- /coffees shows a table of all coffees
- /coffees/:id shows full details for one coffee
- Navigation works between all pages
- Styling looks consistent with home page

Let me know if you hit any issues. I'll be back in a week!
