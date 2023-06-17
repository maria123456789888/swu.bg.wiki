Sure! Here's an example of a sidebar for a GitHub Wiki page using Bootstrap 5:

```html
<div class="container-fluid">
  <div class="row">
    <nav id="sidebar" class="col-md-3 col-lg-2 d-md-block bg-light sidebar">
      <div class="position-sticky pt-3">
        <ul class="nav flex-column">
          <li class="nav-item">
            <a class="nav-link" href="#section1">Section 1</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#section2">Section 2</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#section3">Section 3</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="#section4">Section 4</a>
          </li>
        </ul>
      </div>
    </nav>
    <main class="col-md-9 col-lg-10 ms-md-auto pt-3">
      <h1>GitHub Wiki Page</h1>
      <section id="section1">
        <h2>Section 1</h2>
        <p>Content of section 1 goes here.</p>
      </section>
      <section id="section2">
        <h2>Section 2</h2>
        <p>Content of section 2 goes here.</p>
      </section>
      <section id="section3">
        <h2>Section 3</h2>
        <p>Content of section 3 goes here.</p>
      </section>
      <section id="section4">
        <h2>Section 4</h2>
        <p>Content of section 4 goes here.</p>
      </section>
    </main>
  </div>
</div>
```