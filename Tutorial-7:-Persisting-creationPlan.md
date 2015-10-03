## Persist in-memory creationPlan
Finally we have reached to a stage where we are going to persist the data.

    final ResultMap resultMap = jpaContext.persist(creationPlan);
    
Similar to creationPlan we can print resultMap

    resultMap.print(new Printer() {
        @Override
        public void print(String s) {
            System.out.println("*******" + s);
        }
    });
    
    /*
    └── *ROOT*
            ├── com.github.kuros.entity.Manager|0 [managerId: 1]
            │   ├── com.github.kuros.entity.Employee|0 [employeeId: 1]
            │   └── com.github.kuros.entity.Employee|1 [employeeId: 2]
            └── com.github.kuros.entity.Manager|1 [managerId: 2]
                └── com.github.kuros.entity.Employee|2 [employeeId: 3]
    */

## Accessing Persisted Objects
    
    Employee emp1 = resultMap.get(Employee.class);
    
    Employee emp2 = resultMap.get(Employee.class, 1);
    
    Employee emp3 = resultMap.get(Employee.class, 2);
    
    Manager manager = resultMap.get(Manager.class, 0);
    
    Manager manager2 = resultMap.get(Manager.class, 1);
    
