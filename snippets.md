`codes to refer ``
Create a new js file in src/usingDB/controllers/ and name it Helper.js, add the following code to the file.
/ src/usingDB/controllers/Helper.js
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';

const Helper = {
  /**
   * Hash Password Method
   * @param {string} password
   * @returns {string} returns hashed password
   */
  hashPassword(password) {
    return bcrypt.hashSync(password, bcrypt.genSaltSync(8))
  },
  /**
   * comparePassword
   * @param {string} hashPassword 
   * @param {string} password 
   * @returns {Boolean} return True or False
   */
  comparePassword(hashPassword, password) {
    return bcrypt.compareSync(password, hashPassword);
  },
  /**
   * isValidEmail helper method
   * @param {string} email
   * @returns {Boolean} True or False
   */
  isValidEmail(email) {
    return /\S+@\S+\.\S+/.test(email);
  },
  /**
   * Gnerate Token
   * @param {string} id
   * @returns {string} token
   */
  generateToken(id) {
    const token = jwt.sign({
      userId: id
    },
      process.env.SECRET, { expiresIn: '7d' }
    );
    return token;
  }
}

export default Helper;


We set up a new Helper object with fours methods.

hashPassword() method returns a hashed value of a string using bcrypt packaged exposed hashSync method. hashSync takes in two parameters a string (password) and number of rounds/salt - number of rounds defines the number of times the provided string will be hashed. To generate our salt, we used another bcrypt exposed method genSaltSync and we send in 8 as the number of rounds we want the password to be hashed.
comparePassword() - this helper method will be needed when a user wants to log in to the system. The method accepts two arguments password - log in provided password and hashPassword - hashed password retrieved from the DB based on what password the user used during registration. We used compareSync another bcrypt module exposed method in comparing the two password and it returns either true or false depending on if the two password matches or not.
isValidEmail() method uses regex in validating user's provided email address.
generateToken(): we used jwt.sign(..) in signing user's token, by sending userId as the payload and setting token to expire in 7 days.