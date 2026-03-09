public class PasswordValidator {

    public static void main(String[] args) {

        String password = "Hello@World";

        boolean hasUpper = false;
        boolean hasLower = false;
        boolean hasSpecial = false;
        boolean hasSpace = false;

        if(password.length() >= 8)
        {
            for(int i = 0; i < password.length(); i++)
            {
                char ch = password.charAt(i);

                if(Character.isUpperCase(ch))
                {
                    hasUpper = true;
                }
                else if(Character.isLowerCase(ch))
                {
                    hasLower = true;
                }
                else if(Character.isWhitespace(ch))
                {
                    hasSpace = true;
                }
                else
                {
                    hasSpecial = true;
                }
            }

            if(hasSpace)
            {
                System.out.println("Password should not contain spaces");
            }
            else if(hasUpper && hasLower && hasSpecial)
            {
                System.out.println("Password is Valid");
            }
            else
            {
                System.out.println("Password is Invalid");
            }
        }
        else
        {
            System.out.println("Password must be at least 8 characters");
        }
    }
}
# password-meet
