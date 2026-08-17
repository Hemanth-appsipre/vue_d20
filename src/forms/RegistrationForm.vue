import * as z from 'zod'
export const RegistrationForm = z.object({
    name:z
    .string()
    .min(3,'name must be atleast 3 characters')
    .max(80,'name cannot exceed 80 characters'),
    email:z
    .string()
    .email('enter valid emaai'),
    password:z
    .string()
    .min(8,'password must be 8 characters'),
    confirmPassword:z
    .string(),
    agreed:z.literal(ture,{
        errorMap:()=>({
            message:"Remeber me"
        })
    })
}).refine(
    data => data.password === data.confirmPassword,
    {
        message: 'password must be match'
        path: ['confirmPassword']
    }
)