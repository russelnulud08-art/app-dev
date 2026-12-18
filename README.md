
db.employees.insertMany([
  { _id: 1, Name: "Steve Badiola", Salary: 16099.55, Position: "President", Rank: 1, ReportingTo: null },
  { _id: 2, Name: "Jamir Garcia", Salary: 14567.12, Position: "Vice-President", Rank: 2, ReportingTo: ["President"] },
  { _id: 3, Name: "Reg Rubio", Salary: 13891.22, Position: "Secretary", Rank: 3, ReportingTo: ["Vice-President"] },
  { _id: 4, Name: "Ian Tayao", Salary: 13000, Position: "Treasurer", Rank: 4, ReportingTo: ["Secretary", "Vice-President"] }
])

db.employees.updateMany(
  { ReportingTo: null },
  { $unset: { ReportingTo: "" } }
)

db.employees.updateMany({}, { $inc: { Salary: 5000 } })

db.employees.updateMany(
  { Name: { $in: ["Reg Rubio", "Ian Tayao"] } },
  { $push: { ReportingTo: "President" } }
)

db.employees.find({ Salary: { $gt: 21000 } })

db.employees.find({ Name: { $regex: /^[SR]/ } })

db.employees.find({ ReportingTo: { $ne: "President" } })

db.employees.updateMany({}, [
  { $set: {
      contact: {
        email: { $concat: [
          { $replaceAll: { input: { $toLower: "$Name" }, find: " ", replacement: "." } },
          "@gov.ph"
        ] },
        phone: { $concat: ["+", { $toString: "$Rank" }, " 1234567"] }
      }
  } }
])

db.employees.find().pretty()

db.employees.updateOne({ _id: 1 }, { $set: { contact: { email: "steve.badiola@gov.ph", phone: "+1 1234567" } } })
db.employees.updateOne({ _id: 2 }, { $set: { contact: { email: "jamir.garcia@gov.ph", phone: "+2 1234567" } } })
db.employees.updateOne({ _id: 3 }, { $set: { contact: { email: "reg.rubio@gov.ph", phone: "+3 1234567" } } })
db.employees.updateOne({ _id: 4 }, { $set: { contact: { email: "ian.tayao@gov.ph", phone: "+4 1234567" } } })
