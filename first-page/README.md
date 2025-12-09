# landing-page




/* Header */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #1f2937;
  padding: 0px 200px;
}

ul {
  display: flex;
  gap: 10px;
  list-style: none;
}

a {
  text-decoration: none;
  color: #f9faf8;
}

.logo {
  font-size: 24px;
  color: #f9faf8;
}

.body {
  flex: 1;
  display: flex;
  flex-direction: column;
}
/* First Section */
.first-section {
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #1f2937;
  padding: 50px 200px;
  gap: 50px;
}

.first-section .content {
  display: flex;
  flex-direction: column;
  font-size: 18px;
  color: #e5e7eb;
}

.first-section .hero-main {
  font-size: 48px;
  font-weight: 900;
  color: #f9faf8;
}

.first-section button {
  width: 100px;
  padding: 8px 16px;
  border-radius: 8px;
  background-color: royalblue;
  color: white;
  border: none;
}

.first-section img {
  width: 500px;
  height: 150px;
  object-fit: cover;
}

/* Second Section */
.second-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 50px 200px;
}

.title-text {
  font-size: 36px;
  color: #1f2937;
  font-weight: 900;
}

.second-section .group-card {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 100px;
  margin-top: 20px;
}

.second-section .card {
  text-align: center;
  width: 150px;
}

.second-section img {
  width: 150px;
  height: 150px;
  border-radius: 8px;
  object-fit: cover;
}

/* Third Section */
.third-section {
  display: flex;
  flex-direction: column;
  padding: 50px 200px;
  background-color: #e5e7eb;
}

.third-section .qoute {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-size: 36px;
  color: #1f2937;
  font-weight: 900;
}

.third-section .qoute-author {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  justify-content: center;
}

/* Fourth Section */
.fourth-section {
  display: flex;
  justify-content: space-between;
  margin: 50px 200px;
  padding: 50px;
  border-radius: 8px;
  background-color: #3882f6;
  gap: 24px;
}

.call-action {
  font-size: 24px;
}

.sign-up {
  padding: 10px;
  width: 100px;
  height: 50px;
  border-radius: 8px;
  border: 2px solid white;
  background-color: #3882f6;;
}

/* Footer */
.footer {
  padding: 50px;
  display: flex;
  justify-content: center;
  align-items: self-end;
  background-color: #1f2937;
  color: white;
}
 