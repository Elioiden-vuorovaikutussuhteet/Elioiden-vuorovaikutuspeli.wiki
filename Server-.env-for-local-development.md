Create .env file in server folder

Create a session secret: <br>
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
<br><br>
Create a password hash: (since it's dev the password shouldn't matter            
node -e "require('bcrypt').hash("passwordwithoutquotes".then(console.log)"
<br><br>
.env content: <br>
SESSION_SECRET=secret <br>
ADMIN_PASSWORD_HASH=hash <br>
NODE_ENV=development