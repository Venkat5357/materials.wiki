FetchType.LAZY = Doesn’t load the relationships unless explicitly “asked for” via getter
FetchType.EAGER = Loads ALL relationships

User @OneToOne(fetch=FetchType.EAGER)  or @OneToOne(fetch=FetchType.LAZY) 