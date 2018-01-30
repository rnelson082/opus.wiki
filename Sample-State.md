````
{
  entities: {
    profile: {
      1: { 
         id: 1 ,
         name: "James Smith",
         email: "jsmith@gmail.com",
         phone: "916-123-4567",
         school: "Jesuit High School",
         grade: 11,
         payment_plan: monthly,
         has_paid: false, 
         schedule: "Wednesdays: 3pm",
         stats: {
             TBD (visible to teacher only)
         },
         repertoire: ["Concerto - Mozart", "Five Bagatelles - Finzi", "Rubank"]
       },
       2: { 
         id: 2,
         name: "Kerry Joens",
         email: "kj@gmail.com",
         phone: "916-555-5555",
         school: "St. Francis High School",
         grade: 10,
         payment_plan: weekly,
         has_paid: true, 
         schedule: "Wednesdays: 5pm",
         stats: {
             TBD (visible to teacher only)
         },
         repertoire: ["Concerto - Copland", "Six Bagatelles - Ligeti", "Klose 24"]
      },
    }
 
    session: {
     currentUser: {
       id: 1,
       username: "Ricki N."
       email: "RickiRNelson@gmail.com"
       is_teacher: true
     }
   }
   ui: { loading: true/false }
   errors: {
     session: ["wrong password or username"],
     project: ["please give your project a name"],
     reward: ["reward must have a name"],
     pledges: ["pledge amount must be greater than 0"]
   }
}
