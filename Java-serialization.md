# Ссылки по теме
 * http://javapapers.com/core-java/java-serialization/
 * https://docs.oracle.com/javase/8/docs/platform/serialization/spec/protocol.html
 * https://habrahabr.ru/post/60317/
 * http://www.javaworld.com/article/2072752/the-java-serialization-algorithm-revealed.html

# Пример приложения для кодирования
```java
package test.serialize;

import java.io.*;
import java.util.HashMap;

class Main {
    public static void main(String[] args) throws Exception {
        write((oos)->oos.writeLong(0x123));
        write((oos)->oos.writeInt(0x123));
        write((oos)->oos.writeUTF("a"));
        write((oos)->oos.writeObject("a"));
        write((oos)->oos.writeObject("п"));

        write((oos)->oos.writeObject(new HashMap<>()));
    }

    public static void write(Function<ObjectOutputStream> consumer) throws Exception {
        StringWriter s = new StringWriter();

        ObjectOutputStream oos = new ObjectOutputStream(new HexOutputStream(s));

        consumer.apply(oos);

        oos.flush();

        oos.close();

        System.out.println(s.toString()+"\n");
    }

    public interface Function<T> {
        void apply(T t) throws Exception;
    }

/**
* @see com.sun.corba.se.impl.orbutil
* Got this class for hex dump with some changes.
*/
    public static class HexOutputStream extends OutputStream
    {
        public static final int PADDING = 16;

        static private final char hex[] = {
            '0', '1', '2', '3', '4', '5', '6', '7',
            '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'
        };

        private StringWriter writer;

        private long offset = 0;

        /**
         * Creates a new HexOutputStream.
         * @param w The underlying StringWriter.
         */
        public
        HexOutputStream(StringWriter w) {
            writer = w;
        }


        /**
         * Writes a byte. Will block until the byte is actually
         * written.
         * param b The byte to write out.
         * @exception java.io.IOException I/O error occurred.
         */
        public synchronized void write(int b) throws IOException {
            if (offset % PADDING == 0) {
                for (int i=4*2;i>=0;i--) {
                    int tmpOffset = (int)(offset >> i*4);

                    writer.write(hex[((tmpOffset) & 0xF)]);
                }
                writer.write(": ");
            }

            writer.write(hex[((b >> 4) & 0xF)]);
            writer.write(hex[((b >> 0) & 0xF)]);

            offset++;

            if (offset % PADDING == 0) {
                writer.write("\n");
            } else {
                writer.write(" ");
            }
        }

        public synchronized void write(byte[] b) throws IOException {
            write(b, 0, b.length);
        }

        public synchronized void write(byte[] b, int off, int len)
            throws IOException
        {
            for(int i=0; i < len; i++) {
                write(b[off + i]);
            }
        }
    }
}
```

Пример запуска

```
$ java -cp build/classes/ test.serialize.TestSerialize 
000000000: ac ed 00 05 77 08 00 00 00 00 00 00 01 23 

000000000: ac ed 00 05 77 04 00 00 01 23 

000000000: ac ed 00 05 77 03 00 01 61 

000000000: ac ed 00 05 74 00 01 61 

000000000: ac ed 00 05 74 00 02 d0 bf 

000000000: ac ed 00 05 73 72 00 11 6a 61 76 61 2e 75 74 69
000000010: 6c 2e 48 61 73 68 4d 61 70 05 07 da c1 c3 16 60
000000020: d1 03 00 02 46 00 0a 6c 6f 61 64 46 61 63 74 6f
000000030: 72 49 00 09 74 68 72 65 73 68 6f 6c 64 78 70 3f
000000040: 40 00 00 00 00 00 00 77 08 00 00 00 10 00 00 00
000000050: 00 78 
```