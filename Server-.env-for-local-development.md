Create .env file in server folder

Create a session secret:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

Create a password hash (since it's dev the password shouldn't matter                 
node -e "require('bcrypt').hash("passwordwithoutquotes".then(console.log)"

.env content:
SESSION_SECRET=secret
ADMIN_PASSWORD_HASH=hash
NODE_ENV=development