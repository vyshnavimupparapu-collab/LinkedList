class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
class LinkedList:
    def __init__(self):
        self.head = None

    def add_end(self, data):
        new = Node(data)
        if self.head is None:
            self.head = new
            return
        itr = self.head
        while itr.next:
            itr = itr.next
        itr.next = new
    def add_middle(self,data,pos):
        obj=Node(data)
        if self.head is None:
            self.head=obj
            return
        itr=self.head
        count=0
        while itr:
            if count==pos-1:
                obj.next=itr.next
                itr.next=obj
                break
            count+=1
            itr=itr.next
    def add_begin(self,data):
        obj=Node(data)
        if self.head is None:
            self.head=obj
            return
        obj.next=self.head
        self.head=obj
    def display(self):
        itr = self.head
        while itr:
            print(itr.data, end=" --> ")
            itr = itr.next
ll = LinkedList()
ll.add_end(10)
ll.add_end(20)

print(ll.head.data)
print(ll.head.next.data)
